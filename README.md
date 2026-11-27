# Coulometric Electrospray Mesh for Silent Dosing of Torpid Bats Against White-Nose Fungus

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Energy & Environmental Technologies](https://unpatentable.org/innovation/?domain=energy-environmental-technologies)
**Subdomain:** [Biodiversity Conservation](https://unpatentable.org/innovation/?domain=energy-environmental-technologies&subdomain=biodiversity-conservation)

---

### Why We Invented This Technology
White-nose syndrome has devastated hibernating bat colonies across North America, and the people who pay are rural farming communities: Frank's county-level analysis (reported via Smithsonian) links bat die-offs to about 31% higher insecticide use and about 8% higher infant mortality, roughly 1,334 infant deaths over 2006-2017, and the fungus is still spreading. A 2024 Science paper (Isidoro-Ayza & Klein) showed for the first time how the fungus enters bat skin cells: both its torpor-phase penetration and its arousal-phase uptake depend on the host receptor EGFR, and gefitinib or an anti-EGFR antibody curbed invasion in cultured cells. That gives a concrete molecular target where before there were only blunt fungicides, but the search found no field-deployable way to deliver such a blocker to torpid bats, so without one the losses and the compensating pesticide exposure continue.

### The Innovation
## Abstract
This report discloses a hibernaculum-installed network of silent, upward-firing electrospray emitters that deposit microgram quantities of an EGFR-inhibitor formulation onto torpid bat clusters. The bats, hanging on wet rock, act as the grounded collector, so charged micron droplets drift up field lines instead of settling onto cave floors and pools. Each droplet carries charge, so surrogate-bat sentinel electrodes measure delivered dose as integrated current. Cascaded PID loops regulate spray current and cumulative areal dose. Emitters carry orthogonal current codes, and a wireless-style distributed power-control law balances overlapping plumes. Estimated seasonal drug mass for a whole colony is below one human tablet.

## Background & Prior Work
Isidoro-Ayza and Klein (Science, 2024) reported that *Pseudogymnoascus destructans* (Pd) entry into bat keratinocytes depends on epidermal growth factor receptor (EGFR), and that gefitinib blocked entry in cell culture. No delivery route to wild colonies exists.

Existing field tools work differently:
- **Volatile fogging:** antifungal volatiles (B-23, decanal) are dispersed by a remote-operated fogger (USFWS; PLOS ONE 2022).
- **Substrate spraying:** polyethylene glycol is applied to rock with backpack sprayers (Sewall et al., 2023).
- **Others (from recall):** probiotic sprays, UV-C, and vaccines spread by grooming.

Gefitinib is non-volatile, so vapor routes fail. Conventional fog settles downward, away from ceiling-roosting bats and onto floor fauna and water. None of these methods measures the dose arriving at the bats. This concept differs by using electric-field transport against gravity, charge-based dose measurement at the roost, and closed-loop networked regulation.

## Competitive Landscape & Strategic Edge
Current actors (USFWS, USGS, Bat Conservation International, university groups) pursue volatiles, probiotics, vaccines and environmental cleaning. Agricultural electrostatic sprayers (Law, 1978) and commercial electrospray equipment target crops, coatings and mass spectrometry. Neither field has addressed three blind spots:

1. A torpid bat on wet rock is electrically a grounded protrusion, which makes it an ideal electrostatic collector.
2. Charged sprays are self-metering, because the current arriving at a target is proportional to the mass arriving.
3. Common atomizers and power converters emit ultrasound inside bat hearing bands, whereas DC electrospray is acoustically silent.

Total drug need is micrograms per square metre, so nanolitre-per-minute emitters suffice. That makes season-long battery operation possible without human entry.

## Core Concept
**Node architecture.** Each node is installed in summer, when the hibernaculum is empty, on a non-conductive mast 0.4–1.0 m below a known cluster site. It contains:

- **(a) Emitter:** a wick-fed or fused-silica capillary emitter (25–75 µm bore) aimed upward at +2.5–5 kV, with short-circuit current limited to ≤10 µA.
- **(b) Reservoir:** a sealed 5–20 mL reservoir, self-fed by electric stress (nanoelectrospray mode) or by a gas-pressurized capillary restrictor. There is no pump.
- **(c) Emitter-current monitor:** a floating picoammeter on the emitter.
- **(d) Sentinel electrodes:** two to four "surrogate bats", which are carbon-loaded silicone ovoids about 8 × 4 cm with flocked surfaces. They hang at the cluster margin and return to ground through guarded electrometer inputs (≤1 pA resolution).
- **(e) Arousal sensor:** a passive thermopile array (for example 32 × 24 pixels).
- **(f) Radio:** an IEEE 802.15.4 multi-hop radio.
- **(g) Power and ground:** lithium thionyl chloride cells and a ground clip to wet rock.
- **(h) Silent electronics:** all switching converters run above 300 kHz and are potted. Piezo pumps and vibrating-mesh atomizers are excluded, because devices operating at 10–200 kHz radiate within bat hearing.

**Formulation.** The baseline is gefitinib at 0.2–1 mg/mL in an ethanol/propylene glycol co-solvent, for example 70:30 v/v. Solubility at 2–10 °C must be verified; mild acidification or a DMSO fraction are options. Conductivity K is adjusted to 10⁻⁴–10⁻³ S/m. Low surface tension (about 0.03 N/m) allows a stable cone-jet below corona onset, so no ozone is produced. Established cone-jet scaling (Fernández de la Mora and Loscertales, 1994) gives:

- droplet diameter d ≈ (Qεε₀/K)^(1/3), about 1–2 µm at flow Q = 0.05–0.3 µL/min;
- current I ∝ (γKQ/ε)^(1/2), about 3–20 nA (estimate).

Ethanol evaporates in flight and leaves a hygroscopic glycol–drug residue.

**Transport.** A droplet near half its Rayleigh charge limit has an electrical mobility of about 2 × 10⁻⁵ m²/V·s (estimate). The self-consistent space-charge field between emitter and ceiling is E ≈ (IL/(ZAε₀))^(1/2). For I = 10 nA, gap L = 0.5 m and footprint A = 1 m², this is about 3–6 kV/m, giving an upward drift near 0.1 m/s. That is more than a thousand times the gravitational settling speed of a 1 µm droplet (about 3.5 × 10⁻⁵ m/s). Field lines end on the nearest grounded conductors, which are the bats protruding 4–6 cm below the wet ceiling and the adjacent rock. Deposition is therefore confined to a footprint of about 0.5–1.5 m² instead of the cave air volume.

**Coulometric dosimetry.** By charge conservation, all emitted charge lands on grounded surfaces. The dose per unit charge is κ = c·Q/I_e, where c is drug concentration. Cumulative areal dose at sentinel i is:

D_i(t) = η·(κ/A_s)·∫I_s,i dt

Here A_s is sentinel area. The factor η corrects for charge-to-mass differences among droplet classes, including Rayleigh fission progeny. It is calibrated once on the bench and verified by LC-MS/MS of retrieved sentinels. Q is inferred from I_e through the bench-calibrated scaling law, and cross-checked against a capacitive reservoir-level sensor.

**Control (PID).** There are two cascaded loops plus an interlock.

- **Inner loop (10 Hz):** a PID controller adjusts emitter voltage V_e to hold I_e at its set-point I_set. Voltage is ramped at ≤50 V/s so the field never appears abruptly. Current ripple above 10% RMS indicates loss of cone-jet mode and triggers derating or a fault.
- **Outer loop (1 min):** a velocity-form PID tracks the dose-rate trajectory r*_i = (D* − D_i)/(time left in the dosing window). The measured rate is r_i = ηκI_s,i/A_s, and the outputs are I_set and duty cycle. The integrator is clamped (anti-windup) and frozen during interlocks.
- **Dose set-point:** D* is 1–10 ng/cm² per 14-day window. As an estimate, 1 ng/cm² fully absorbed into a 10 µm epidermis corresponds nominally to about 2 µM. Dose-ranging must fix the value.
- **Spray time:** at c = 0.5 mg/mL and Q = 0.1 µL/min, covering 1 m² takes about 3–33 hours per window (estimate).
- **Arousal interlock:** any thermopile pixel more than 3 K above the rolling background marks an aroused bat. Voltage ramps down and resumes 2 hours after the last warm pixel. This avoids dosing euthermic bats that are breathing, grooming or flying.

**Mesh layer.** Each emitter j superimposes a ±10% modulation on I_set using a unique orthogonal binary code (chip period 20 s, length 32–64). The chip period is far slower than the seconds-long plume transit. Each sentinel correlates its current against all codes to estimate a coupling matrix G_ij, the fraction of emitter j's charge reaching sentinel i. This is the analogue of link gain in a radio mesh.

Nodes exchange G_ij and dose state over the multi-hop radio and apply a Foschini–Miljanic-style update:

u_j(k+1) = u_j(k)·[r*_i/r_i(k)]^α, with 0 < α ≤ 1

This is integral action in the log domain. It is clipped so that the summed current in any overlapping footprint stays under a field-cap limit. The effects are:

- overlapping plumes do not double-dose;
- neighbours compensate for a clogged emitter, giving self-healing;
- total emission is minimized.

Radio loss fails safe. Each node continues local PID control against its own sentinels, and switches off if sentinel signals are lost.

**Optional embodiment.** A repeller ring at emitter potential can sharpen the footprint for small clusters. The risk is a higher local field at the fur, so this embodiment must be validated for non-arousal before use.

## Physics & Logical Feasibility
The mechanism relies on established electrohydrodynamics. Cone-jet electrospray routinely delivers nanolitre-per-minute flows with nanoampere currents, and charged droplets follow field lines to grounded conductors. This is the basis of electrostatic crop spraying and electrospray deposition.

- **Energy:** spray power is about 5 kV × 10 nA = 50 µW. Converter overhead of about 50 mW for 33 hours per window is under 2 Wh, or roughly 20 Wh per season (estimate). One or two D-size lithium cells cover this.
- **Mass:** 10 ng/cm² equals 100 µg/m² per window. Over 12 windows and 30 m² this is about 36 mg per season (estimate), against a 250 mg human tablet.
- **Grounding:** nanoampere return currents through wet limestone produce negligible voltage drop.

Critical assumptions are that guarded insulators with long creepage paths (PTFE/FEP sheds) keep leakage below signal currents at 100% humidity, and that fields of a few kV/m do not arouse bats. The second assumption is untested.

## Implementation Readiness & Key Constraints
1. **Year 1:** bench emitter and formulation work at 2–10 °C and saturated humidity. Calibrate κ and η. Map deposition on bat-shaped phantoms mounted on wet limestone.
2. **Years 1–2:** confirm acoustic silence (10–200 kHz) and field-tolerance in captive torpid bats under permit, using temperature loggers to count arousals. Run topical gefitinib safety and dose-ranging in captive Pd-exposed bats.
3. **Years 2–3:** pilot in one gated hibernaculum with dense *Myotis* clusters.
4. **Years 4–5:** multi-site trials.

Dependencies are in vivo efficacy of topical EGFR inhibition (currently in vitro only), FDA Center for Veterinary Medicine authorization, and Endangered Species Act permits. Estimated development cost is $8–20 million, far under the ceiling. Estimated node bill of materials is $300–800.

## Utility & Purpose
White-nose syndrome has devastated several North American hibernating bat species, and managers cannot handle thousands of torpid animals without causing lethal arousals. This system delivers a host-directed invasion blocker repeatedly through winter with no human entry, airflow, light or audible ultrasound. It also places almost no drug in cave air, water or floor sediments.

Beneficiaries are wildlife agencies, cave and mine managers, and agriculture that relies on insect-eating bats. Immediate use cases are gated mines, tunnels and caves where *Myotis* species form dense ceiling clusters. In such sites a few dozen nodes could cover most of a colony.

## Potential Applications & Impact
The platform is agent-agnostic. The same charge-metered, ceiling-directed delivery could apply other non-volatile agents (antifungals, probiotics in compatible carriers, topical vaccines), with dose verified in real time. The sentinel-coulometry and coded-emitter method applies to any multi-nozzle electrostatic application where target dose is otherwise unmeasurable. Examples are greenhouse crop protection, livestock housing, and conservation dosing of other roosting or nesting wildlife.

For conservation science, the system produces a dose record per roost and per window, which enables proper dose–response field trials. For engineering, it shows that distributed power-control laws from wireless networks transfer to physical mass-delivery fields, with charge acting as both carrier and measurement channel.

## Market/Adoption Feasibility (If Applicable)
Hardware uses commodity parts: high-voltage modules, electrometer amplifiers, thermopile arrays and 802.15.4 radios. A 30-node hibernaculum installation is estimated at under $50,000 including gateway, and seasonal drug cost is negligible. Buyers are public agencies and conservation NGOs, so open publication suits procurement.

Barriers are regulatory approval for a wildlife drug, proof of efficacy, radio propagation in tortuous passages (solved by one node per bend, or leaky-feeder cable), and summer-only installation windows. Cave temperatures are stable, which simplifies viscosity-dependent flow calibration.

## Risk & Counterarguments
- Fur intercepts most spray, and folded wing membranes are electrostatically shielded. Efficacy may depend on exposed forearms, ears and muzzle, plus redistribution by grooming.
- Topical EGFR inhibition is unproven in vivo and may impair epidermal repair. Dosing should stop several weeks before emergence.
- Bats may sense kV/m fields.
- Solitary and crevice-roosting species are poorly served.
- Charge-to-mass variability biases coulometric dose.
- Condensation may cause high-voltage leakage or emitter clogging.
- Ceiling invertebrates and biofilms receive some agent.
- Ingestion through grooming is estimated to be orders of magnitude below clinical doses per kilogram, but bat pharmacology is unknown.

## Open Questions & Future Research Directions
- What epidermal concentration blocks Pd entry in live torpid skin, and how long does a deposit persist at 5 °C?
- Do torpid bats detect DC fields or nanoampere charge flux?
- What is the true bat-versus-rock deposition ratio, and can field shaping raise it?
- Can thermopile arousal maps track cluster relocation and re-aim emitter arrays?
- Which carriers maximize transfer from fur to skin?
- What are the degradation pathways of deposited inhibitor on wet limestone?
- Can coded-current tomography with more sentinels reconstruct full ceiling dose maps?

## Novelty Threshold Justification
**Medium Novelty**, as a cross-domain synthesis with new central mechanisms. Electrospray, electrostatic crop spraying and Foschini–Miljanic power control each exist. The closest white-nose art is remote fogging of volatiles ([PLOS ONE 2022](https://journals.plos.org/plosone/article?id=10.1371%2Fjournal.pone.0278603)) and substrate spraying ([Sewall 2023](https://zslpublications.onlinelibrary.wiley.com/doi/10.1111/acv.12852)). The closest electrospray art monitors emitter-side current ([US20090152371A1](https://patents.google.com/patent/US20090152371A1/en)) or uses current for gap control ([US20190004086](https://www.freepatentsonline.com/y2019/0004086.html)). Three searches found no electrostatic delivery to bats and no target-side coulometric dose loop. The new elements are roosting bats as grounded collector, code-multiplexed sentinel coulometry, and networked PID dose balancing.

## References & Prior Art Checks
- Isidoro-Ayza & Klein, Science 2024: https://www.science.org/doi/10.1126/science.adn5606
- USFWS treatment overview: https://www.fws.gov/story/preventing-and-treating-white-nose-syndrome
- Antifungal volatile strategy, PLOS ONE 2022: https://journals.plos.org/plosone/article?id=10.1371%2Fjournal.pone.0278603
- Sewall et al., Animal Conservation 2023: https://zslpublications.onlinelibrary.wiley.com/doi/10.1111/acv.12852
- US20090152371A1: https://patents.google.com/patent/US20090152371A1/en
- US20190004086: https://www.freepatentsonline.com/y2019/0004086.html
- From recall: Fernández de la Mora & Loscertales, J. Fluid Mech. 1994; Foschini & Miljanic, IEEE Trans. Veh. Technol. 1993; Law, Trans. ASAE 1978.

**Prior art searched:**
1. "Isidoro-Ayza Klein Pseudogymnoascus destructans keratinocytes EGFR gefitinib torpor arousal Science 2024". Used the Science article and its PubMed record (https://pubmed.ncbi.nlm.nih.gov/38991070/).
2. "white-nose syndrome hibernaculum treatment delivery electrostatic spray OR electrospray OR fogger OR aerosolization torpid bats automated". Used the USFWS page, the PLOS ONE volatile study and Sewall et al. 2023. No electrostatic or electrospray delivery was found.
3. "electrospray deposition closed-loop control target current measurement deposited dose feedback multiple emitters patent". Used US20090152371A1 and US20190004086. No target-side dose-feedback loop was found.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/coulometric-electrospray-mesh-for-silent-dosing-of-torpid-bats-against-white-nose-fungus)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-coulometric-electrospray-mesh-for-silent-dosing-of-torpid-bats-against-white-nose-fungus)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-coulometric-electrospray-mesh-for-silent-dosing-of-torpid-bats-against-white-nose-fungus)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/11/Coulometric-Electrospray-Mesh-for-Silent-Dosing-of-Torpid-Bats-Against-White-Nose-Fungus.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/11/Implementation-Guide-Coulometric-Electrospray-Mesh-for-Silent-Dosing-of-Torpid-Bats-Against.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/11/Industry-Impact-Report-Coulometric-Electrospray-Mesh-for-Silent-Dosing-of-Torpid-Bats-Again.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/cMIlIDWx_Q4ujHZYkibJ_vwwpmSjwpqHuAGWpaR4IEw)
- [View Implementation Guide on Arweave](https://arweave.net/dH9hQAb1NHxD6FM7qaDeYYKFNJ8Ng4ezfo5C6AxRwMM)

**Suggested Citation:**
> Unpatentable.org (2026). *Coulometric Electrospray Mesh for Silent Dosing of Torpid Bats Against White-Nose Fungus.* Defensive Publication Series.
> https://unpatentable.org/innovation/coulometric-electrospray-mesh-for-silent-dosing-of-torpid-bats-against-white-nose-fungus

---

```json
{
  "domain": "Energy & Environmental Technologies",
  "subdomain": "Biodiversity Conservation",
  "published": "2026-11-27",
  "arweave_main_tx": "cMIlIDWx_Q4ujHZYkibJ_vwwpmSjwpqHuAGWpaR4IEw",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "dH9hQAb1NHxD6FM7qaDeYYKFNJ8Ng4ezfo5C6AxRwMM",
  "value_unlocked": "$24B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
