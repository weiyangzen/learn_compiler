# Research: sources/bpf-next/include/dt-bindings/soc/bcm6362-pm.h

Source group: `group-003739-be2b1a7b9462`
Grouped report: `Docs/researches/groups/group-003739-be2b1a7b9462_research.md`

## `sources/bpf-next/include/dt-bindings/soc/bcm6362-pm.h`
BCM6362 power-domain IDs, closely paralleling BCM63268 but with `ADSL_PHY` and `GMII_PADS`. Role is again DT ABI for the BMIPS PM driver. Risk is accidental reuse of IDs across SoCs; values are only meaningful within the matching controller.
