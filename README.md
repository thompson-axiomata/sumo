## SUMO · Independent study guide

[Teaching example in WebVOWL](https://webvowl.thompsonaxiomata.com/#sumo-example) · [Explore the Atlas record](https://thompsonaxiomata.com/atlas/record/sumo/) · [Publisher resource](https://www.ontologyportal.org/)

The original theory uses SUO-KIF. A complete current OWL translation with redistribution terms was not verified.

Suggested Upper Merged Ontology connects general categories with more specialized domain theories.

```mermaid
flowchart LR
    A["Shipment"] -->|"has destination"| B["Warehouse"]
    B -->|"located in"| C["City"]
```

*Illustrative relationships in plain language. Consult the publisher for formal definitions and reuse terms.*

This personal fork follows [ontologyportal/sumo](https://github.com/ontologyportal/sumo) at [`858d1e8314`](https://github.com/ontologyportal/sumo/commit/858d1e83142657cb03d2468205893fa157de0e68). The diagram and links are independent additions by [Thompson Axiomata](https://thompsonaxiomata.com/atlas/). The original [SUMO README](README.txt) accompanies the SUO-KIF sources. Credit to Articulate Software and Infosys.
