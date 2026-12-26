# Shear-Melted Colloidal Crystal Cap Band That Shows Whether Today&#8217;s Medicine Was Already Taken

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Life Sciences & Biotechnology](https://unpatentable.org/innovation/?domain=life-sciences-biotechnology)
**Subdomain:** [Biopharmaceuticals](https://unpatentable.org/innovation/?domain=life-sciences-biotechnology&subdomain=biopharmaceuticals)

---

### Why We Invented This Technology
Someone who takes a routine medicine stands at the sink and cannot remember whether they already took today's dose, because the bottle or loose strip looks the same before and after. Assuming about 1 billion daily medicine takers (our estimate, not a measured count), most lose only seconds, but a wrong guess means a missed dose or a double one, which matters most with blood thinners, insulin and other diabetes drugs, and for older adults and carers. US poison centers logged [361,402 unintentional therapeutic error exposures in 2024, 46 of them fatal](https://pmc.ncbi.nlm.nih.gov/articles/PMC13633213), covering all error types and not just double doses. Double dosing was [56.3% of reported antithrombotic errors](https://onlinelibrary.wiley.com/doi/full/10.1002/ajh.27595), [29.1% of diabetes drug errors](https://pmc.ncbi.nlm.nih.gov/articles/PMC11412010) and [37.3% of error calls about people 65+ in an Alabama study](https://pubmed.ncbi.nlm.nih.gov/27255092/). Most double doses do no lasting harm, but if nothing changes, the avoidable calls, hospital visits and skipped doses continue. Pill organizers, apps and timer caps help only people who fill, charge, buy or remember to use them.

### The Innovation
## Abstract
A thin adhesive band, applied once to an existing medicine cap, shows a bright green symbol when a dose is due and goes black when the cap is used. The symbol is a sealed film of microscopic spheres that self-assemble into a light-reflecting colloidal crystal. The twist that opens the cap must first shear this film, which melts the crystal mechanically. At rest, the spheres recrystallize over roughly 18–24 hours and the green returns. Crystallization is therefore both clock and display, and the opening motion is the only power source. The band needs no battery, phone, refill or added step. It borrows from bumblebees, which avoid flowers bearing a recent visitor's fading scent mark.

## Background & Prior Work
Existing reminders split into two groups. Resettable ones are electronic: [US6335692](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/6335692) hides a "permissive" symbol until the dosing interval ends, and [US6424599](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/6424599) restarts a time-since-opening display. Passive ones are generally single-use: [US4229813A](https://patents.google.com/patent/US4229813A/en) wicks silicone oil along a strip for 24 hours. The mechanical cap in [US8689988](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/8689988) advances a marker at each closure but does not measure elapsed time.

Colloidal inks whose ordering time stretches from minutes to days with resin choice [are published](https://www.science.org/doi/10.1126/sciadv.abj8780), as are liquid photonic crystals that [lose color when disturbed and recover at rest](https://www.sciencedirect.com/science/article/abs/pii/S014372082200835X). This concept differs by using slow, wall-suppressed recrystallization as a repeatable dose-interval clock, reset through a load path that the package's own opening force cannot bypass.

## Competitive Landscape & Strategic Edge
Current options are electronic timer caps, app-linked bottles, weekly organizers and single-use elapsed-time labels. Each adds a battery, a phone, a weekly filling chore or a daily replacement. Photonic-crystal researchers usually want fast recovery, because slow ordering looks like a defect; reminder designers usually assume that a resettable timer needs a spring or a circuit. The missed opportunity lies between them: slow recrystallization is a free, self-rewinding clock. The band's advantage is that it has one active material, no consumable and one visual rule: green symbol means due, black means taken. It also suits generic medicines, because the pharmacy bottle and its contents remain unchanged.

## Core Concept
**Biological rule.** Bumblebees leave traces on flowers simply by landing. Later foragers detect the trace, skip the flower, and return once it has faded and nectar has refilled. Three features transfer: the mark is a by-product of the visit, it expires on the refill timescale, and it is read before effort is spent. Here, the mark is disorder in a crystal.

**Construction.** From the cap outward, the band comprises:
1. Pressure-sensitive adhesive on a black 75 µm polyester base.
2. Glass spacer beads, 60 µm in diameter, bonded only to the base at 2–5 per mm².
3. A 60 µm film of colloidal suspension in sealed cells about 8 mm high, repeated at 12 mm pitch so the band can be cut between cells.
4. A clear 75 µm outer skin carrying an opaque mask with a large sun-shaped window over each cell.

Each cell's perimeter is a slack rolling fold of 12–25 µm thermoplastic polyurethane, letting the skin slide without straining the seal. The skin's ends are joined by a tab, forming a loop that floats around the fixed base.

**Forced reset.** Interlocking lugs, 0.4 mm high with 1.2 mm of clearance, sit in the dry margins above and below the cells. The band covers the cap's gripping surface, so finger torque must pass through the skin. The skin slides 1.2 mm before the lugs engage and turn the cap. Shearing therefore precedes opening, as a series load path rather than a user action. Closing drives the skin back the other way, recentering it without a spring and starting the clock at the last movement. Lifting or shaking the bottle causes no relative wall motion and should not erase the signal.

**Suspension.** The spheres are poly(methyl methacrylate) with grafted polydimethylsiloxane (PDMS) chains. Effective radius a is 103 nm, size polydispersity 4–6%, and effective volume fraction φ 0.53–0.56 (nominal 0.545). The medium is PDMS oil of about 1 Pa·s. Grafting should be sparse enough for the oil to penetrate the brush, avoiding attraction between spheres. A trace of oil-soluble black dye, or carbon black below 0.05 wt%, suppresses stray scattering.

**Color.** The crystal's plane spacing is d = (16πa³/3φ)^(1/3)/√3 ≈ 186 nm. With mean refractive index 1.44, the reflected wavelength is λ = 2nd ≈ 536 nm, close to peak daylight eye sensitivity. When disordered, the film loses this reflection and the black base shows through.

**Clock equation.** Recrystallization half-time is

t₅₀ = Θ(φ, polydispersity) × 6πηa³/kT

where η is oil viscosity, k is Boltzmann's constant and T is absolute temperature. The Brownian time 6πηa³/kT is 5.0 s at 25 °C, so an 18-hour half-time requires Θ ≈ 13,000. This is a design target to be calibrated, not a measured value. Set φ and polydispersity first, then use oil viscosity as the linear trim: doubling η doubles t₅₀.

**Switch-like display.** Many small crystals nucleate and grow together, giving the Avrami form

X = 1 − exp[−0.693(t/t₅₀)^m], with m expected to be 3–4

For m = 4 and t₅₀ = 18 h, the calculated crystalline fraction is:

| Time after closing | Crystalline fraction |
|---|---|
| 6 h | 1% |
| 12 h | 13% |
| 18 h | 50% |
| 24 h | 89% |

The window thus stays dark through the day and brightens mostly overnight.

**Anti-template walls.** Smooth walls promote early crystallization, which would falsely signal "due." Both inner surfaces therefore carry a random, fused coating of mixed 1–5 µm particles. This roughness frustrates wall ordering, prevents slip and, with the spacer beads, stirs the film during shear.

**Reset condition.** Moving 1.2 mm across 60 µm gives a strain of 20. Over 0.3 s, the shear rate is 67 s⁻¹ and the Péclet number (shear rate × Brownian time) is about 330. Slow shear can order colloids, so the acceptance test must include a gentle two-second opening (Péclet number about 50) and require immediate darkness.

**Formats.** Screw caps, including dropper bottles, use the band. Push-on pen caps use a sleeve with axial lug clearance. For strips, a hinge patch bridges the carton's tuck flap. Bending through 90–180° slides two films with mid-planes 135 µm apart by about 0.2–0.4 mm, a strain of 3.5–7 across the gap, whose erasure must be verified separately.

**Manufacture and calibration.** Disperse the spheres in oil, de-gas, roll-coat, seal the cells and laminate. Shear each batch at 50 s⁻¹, record reflectance at 536 nm for 30 hours at 15, 25 and 35 °C, then blend oil viscosities to correct t₅₀. Release bands only if the first post-shear reading is dark.

## Physics & Logical Feasibility
Crystallization is spontaneous at this volume fraction; shear supplies the work that disrupts it. Assuming a relative viscosity of 20, stress is about 1.3 kPa. Over 8 cm² this needs roughly 1 N and 1.3 mJ per stroke, or 0.02 N·m on a 38 mm cap, small beside typical opening torque.

Hard-sphere ordering is driven by entropy, so temperature acts mainly through viscosity. Taking PDMS flow activation energy as about 15.5 kJ/mol, estimated t₅₀ is 23 h at 15 °C, 18 h at 25 °C and 14 h at 35 °C. Refrigerated pens would drift to about 30 h and need oil near 0.6 Pa·s. Sedimentation is below 1 µm per day. Critical assumptions are stable steric grafting, complete shear melting and the target Θ.

## Implementation Readiness & Key Constraints
The physics is established, but the assembled device is untested. A 15–18 month plan, with estimated costs totaling $230,000, is:
- **Months 1–5:** particle synthesis and viscosity series ($60,000).
- **Months 4–8:** combined shear and reflectance testing ($50,000).
- **Months 7–12:** lamination, lug tooling and leak testing ($60,000).
- **Months 11–16:** 1,000-cycle endurance and readability trials, including low-vision users ($40,000).
- **Months 15–18:** regulatory review and open documentation ($20,000).

The first go/no-go test is simple: a hand-sheared film between roughened plates must go dark immediately and recover in 16–20 hours at 25 °C over 30 cycles. The main dependencies are particle uniformity, durable slack seals and band sizes covering common cap diameters.

## Utility & Purpose
The band answers one question before the bottle is touched: has today's dose been taken? If one billion people each lose 15 seconds daily, as the brief illustratively assumes, about four million hours are lost each day. The band replaces that doubt with a glance. Primary beneficiaries are older adults, people with memory difficulties, caregivers sharing responsibility and patients with limited literacy. Presence or absence of a symbol requires no reading, number or color naming. Immediate use cases are once-daily tablets in screw-cap bottles, such as blood pressure, thyroid and cholesterol medicines, where one package is opened once per day.

## Potential Applications & Impact
Beyond daily tablets, changing oil viscosity gives other intervals; a twice-daily version needs roughly half the 18-hour half-time. The same film could show when a shared inhaler was last used, a catheter port was last accessed, a surface was last cleaned or a pet was last fed.

As an enabling technology, the wider contribution is a passive, rewindable timer whose period follows a simple scaling law and whose reset is built into a load path. That could give low-resource clinics time awareness without electronics, and give adherence researchers a low-cost comparison arm. It may also encourage colloid scientists to treat slow crystallization as a useful design output. Long-term clinical benefit remains a hypothesis until controlled trials measure missed and double doses.

## Market/Adoption Feasibility (If Applicable)
An 8 cm² band holds only about 48 µL of suspension, so active material should cost cents or less at scale. A finished cost of $0.10–$0.40 is an estimate that depends on lamination yield. Pharmacies could apply bands at dispensing, or users could apply one themselves and move to a new band with each new bottle. Roll coating, heat sealing and die cutting are mature processes. The main barriers are cap-size variety, proof of timing accuracy and establishing regulatory classification. Open publication allows several manufacturers to supply the band, while calibration data and quality control remain practical grounds for competition.

## Risk & Counterarguments
The band records opening, not swallowing. Opening the cap merely to check, or a child twisting it, falsely shows "taken" and could cause a missed dose. Incomplete melting could falsely show "due" and invite a double dose, so immediate darkness is the critical safety specification. Heat shortens the interval; partial color at intermediate times may confuse. Narrow-band green may be weak in dim light, and total blindness is not served. Loose strips without cartons are not covered. High-risk medicines, such as anticoagulants, insulin and opioids, should be excluded until validated. The band must not impair child resistance, obscure labels or leak; medical-device rules may apply.

## Open Questions & Future Research Directions
The first question is how Θ varies with volume fraction, polydispersity and repeated shear, since residual crystal fragments could shorten later cycles. Others are whether everyday vibration accelerates ordering, which roughness best suppresses wall crystals, and what minimum strain reliably erases the film in the flap format. Brighter particles with higher refractive-index contrast should be tested against the added haze they cause. Human studies should measure correct reading at one metre in dim light, among people with cataract, color-vision deficiency and low literacy. Later work could develop refrigerated grades, a tactile companion signal and lower-impact, recyclable laminates.

## Novelty Threshold Justification
**Medium Novelty:** a cross-domain synthesis with a specific new mechanism. The closest functional art is electronic [US6335692](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/6335692). The closest material art is the [viscosity-dependent colloidal ink work](https://www.science.org/doi/10.1126/sciadv.abj8780). The closest photonic indicator is [US20130148690A1](https://patents.google.com/patent/US20130148690A1/en), which irreversibly locks a color. Shear melting, structural color and recovery at rest are individually known and not claimed as new. The new combination is recrystallization time as a repeatable dose clock, wall texture that prevents premature "due" signals, and lost-motion lugs that force crystal melting before package opening. Three searches did not find this combination; that supports novelty but does not prove it.

## References & Prior Art Checks
Recalled, not retrieved:
- Pusey & van Megen, *Nature*, 1986: hard-sphere colloid phases.
- Ackerson & Pusey, *Physical Review Letters*, 1988: shear-induced order.
- Hoffman, *Transactions of the Society of Rheology*, 1972: order–disorder under shear.
- Goulson, Hawson & Stout, *Animal Behaviour*, 1998: bumblebees avoiding visited flowers.

Search results were reviewed as excerpts, not full patent claims. No freedom-to-operate opinion is offered.

**Prior art searched:**
1. Query: "self-resetting passive elapsed time indicator label medication bottle cap opening color change returns after 24 hours no electronics patent"
   - Used: [US4229813A](https://patents.google.com/patent/US4229813A/en), [US6335692](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/6335692), [US6424599](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/6424599), [US8689988](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/8689988)
2. Query: "shear-melted colloidal photonic crystal liquid film recrystallization elapsed time indicator structural color erased by shear recovers over hours"
   - Used: [colloidal photonic inks](https://www.science.org/doi/10.1126/sciadv.abj8780), [liquid photonic crystals on textiles](https://www.sciencedirect.com/science/article/abs/pii/S014372082200835X)
3. Query: "colloidal crystal photonic crystal time indicator label patent reusable recrystallization viscosity medication package opened "colloidal crystal" elapsed time or time-temperature indicator"
   - Used: [US20130148690A1](https://patents.google.com/patent/US20130148690A1/en)

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/shear-melted-colloidal-crystal-cap-band-that-shows-whether-todays-medicine-was-already-taken)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-shear-melted-colloidal-crystal-cap-band-that-shows-whether-todays-medicine-was-already-taken)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-shear-melted-colloidal-crystal-cap-band-that-shows-whether-todays-medicine-was-already-taken)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Shear-Melted-Colloidal-Crystal-Cap-Band-That-Shows-Whether-Todays-Medicine-Was-Already-Taken.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Shear-Melted-Colloidal-Crystal-Cap-Band-That-Shows-Whether-Todays-Medi.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Shear-Melted-Colloidal-Crystal-Cap-Band-That-Shows-Whether-Todays-Me.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/QX8MbQtPf1iX-VwSruQbSGc_Es8RKRbfTGdOJ3BQ7JY)
- [View Implementation Guide on Arweave](https://arweave.net/0T6OcxCtlAAO3l-7w2_i6I6VLD77TkneAQ3HUKiL_ek)

**Suggested Citation:**
> Unpatentable.org (2026). *Shear-Melted Colloidal Crystal Cap Band That Shows Whether Today&#8217;s Medicine Was Already Taken.* Defensive Publication Series.
> https://unpatentable.org/innovation/shear-melted-colloidal-crystal-cap-band-that-shows-whether-todays-medicine-was-already-taken

---

```json
{
  "domain": "Life Sciences & Biotechnology",
  "subdomain": "Biopharmaceuticals",
  "published": "2026-12-26",
  "arweave_main_tx": "QX8MbQtPf1iX-VwSruQbSGc_Es8RKRbfTGdOJ3BQ7JY",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "0T6OcxCtlAAO3l-7w2_i6I6VLD77TkneAQ3HUKiL_ek",
  "value_unlocked": "$1.2B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
