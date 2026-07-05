# 1-Meter Tailless RC Flying Wing (B-2 Spirit Inspired)

An engineering study, aerodynamic analysis, and structural CAD design for a 1-meter wingspan, tailless RC flying wing aircraft[cite: 2]. Inspired by the pure Blended Wing Body (BWB) architecture of the Northrop B-2 Spirit, this project scales down and adapts complex aerospace principles to meet the practical structural constraints of an RC model using an interlocking skeletal matrix[cite: 2].

---

---

## Key Features

* **Tailless Design Stabilization:** Eliminates parasitic drag by completely removing the fuselage, vertical fins, and traditional empennage[cite: 2]. Stability is achieved entirely through geometric optimization and airfoil selection[cite: 2].
* **Aerodynamic Verification:** 2D analysis conducted via XFLR5 validates a self-correcting pitching moment ($C_m$) curve to guarantee native longitudinal stability[cite: 2].
* **Parametric CAD Modeling:** Engineered in Autodesk Fusion 360 using a top-down slicing workflow[cite: 2]. Every component is kept un-fused as an independent solid body, fully optimized for immediate vector export (DXF/SVG) and automated laser-cut nesting routines[cite: 2].
* **Interlocking Three-Spar Matrix:** Creates a robust box-beam core capable of handling demanding bending and torsional loads while streamlining manual alignment during workshop assembly[cite: 2].
* **Integrated Subsystems:** Features a central blended aerodynamic spine housing a sliding battery tray, radio receiver, dual ESCs, and a servo-actuated cargo drop mechanism[cite: 2].

---

## Aircraft Specifications & Dimensions

* **Wingspan ($b$):** $1000\text{ mm}$ total ($500\text{ mm}$ half-panels)[cite: 2]
* **Root Chord ($C_{\text{root}}$):** $400\text{ mm}$[cite: 2]
* **Tip Chord ($C_{\text{tip}}$):** $50\text{ mm}$[cite: 2]
* **Leading Edge Sweep:** $33^{\circ}$ backward sweep[cite: 2]
* **Dihedral Angle:** $1.5^{\circ}$ to $2.0^{\circ}$ (Target: $1.5^{\circ}$) to provide structural roll stability[cite: 2]
* **Total Wing Area ($S$):** $0.173\text{ m}^2$ ($1730\text{ cm}^2$)[cite: 2]
* **Aspect Ratio ($AR$):** $5.78$[cite: 2]
* **Target Total Mass ($m$):** $700\text{ g}$ ($0.70\text{ kg}$) including structural airframe, electronics, and payload[cite: 2]

---

## Aerodynamic & Performance Summary

### Airfoil Configuration
The project utilizes a uniform **MH 45 airfoil profile** ($9.85\%$ thickness) from the root centerline out to the wingtips[cite: 2]. Because a tailless wing has no tailplane to counteract nose-down pitching moments, the MH 45 features an engineered upward-curving trailing edge (reflex)[cite: 2]. This built-in reflex generates a positive pitching moment ($C_m > 0$), maintaining level flight naturally[cite: 2].

### XFLR5 Flight Performance Metrics
* **Reynolds Number ($R_e$):** Evaluated at $\sim325,000$ (cruise speed of $12\text{ m/s}$), ensuring airflow stays cleanly attached to keep drag low and control surfaces highly responsive[cite: 2].
* **Lift Coefficient ($C_L$):** Cruising at a low-drag angle of attack yields a calculated $C_L = 0.45$[cite: 2].
* **Aerodynamic Efficiency ($L/D$):** Achieves a high glide ratio of **$\sim12.82$**, allowing the aircraft to glide nearly 13 meters forward for every 1 meter of altitude loss with the motors off[cite: 2].
* **Critical Balance Point ($X_{CG}$):** Positioned strictly at $17.5\text{ cm}$ back from the absolute nose apex to uphold a conservative static margin of $5\%$ to $7\%$[cite: 2].

---

## Structural Framework & Manufacturing

The internal airframe consists of an interlocking skeletal network optimized for a hybrid of 3/5mm Depron foam skins, balsa, and aircraft plywood[cite: 2]:

* **Spar 1 (12.5% Chord):** $3\text{ mm}$ balsa wood front structural profile[cite: 2].
* **Spar 2 (30.0% Chord):** $5\text{ mm}$ high-strength aircraft plywood main spar core[cite: 2].
* **Spar 3 (70.0% Chord):** $3\text{ mm}$ balsa wood rear support rail[cite: 2].
* **Rib Stations:** Six distinct transverse rib profiles spaced precisely $8.33\text{ cm}$ apart across the semi-span[cite: 2].
* **Flight Control Surfaces:** Hybrid outboard elevons spanning from $Y = 25.0\text{ cm}$ to the wingtip, occupying the rear $25\%$ of the local chord[cite: 2]. Features a symmetric $45^{\circ}$ equal-distance chamfer on the hinge line to accommodate $\pm25^{\circ}$ of clear rotational travel[cite: 2].
* **Propulsion Plant:** Twin 2204 brushless motors configured as centerline pushers, anchored directly to a $3\text{ mm}$ plywood firewall[cite: 2].
* **Stabilizers:** Low-drag, $110\text{ mm}$ tall vertical winglets are filleted onto the outermost wingtip plane to dampen lateral-directional oscillations[cite: 2].
