# Research: sources/bpf-next/sound/pci/au88x0/au88x0_a3d.h

Source group: `group-004238-9c5d04f4cbe7`
Grouped report: `Docs/researches/groups/group-004238-9c5d04f4cbe7_research.md`

## `sources/bpf-next/sound/pci/au88x0/au88x0_a3d.h`
Purpose: A3D register map, array sizes, control IDs, and the in-memory `a3dsrc_t` state container.

Important symbols/configuration: `HRTF_SZ=0x38`, `DLINE_SZ=0x28`; `a3dsrc_t` holds cached HRTF, ITD, ILD, delay-line, and filter data plus `source/slice` indices and owning `vortex`. Register banks A/B and slice-global registers are defined explicitly. Address generators `a3d_addrA/B/S` encode slice/source layout.

Dependencies: used by `au88x0_a3d.c` and indirectly by core routing/PCM code.

Integration role: this header is the ABI between driver logic and the A3D hardware register layout.

Risks: `CTRLID_ILD` and `CTRLID_GAINS` both exist, but the implementation uses `CTRLID_GAINS`; naming suggests churn. Comments note uncertainty around source sizes and ITD delay-line length.

Study notes: bank A uses source stride `0x3A4`, bank B uses `0x2C8`; slice stride is `0x2000`. That difference explains why many stereo writes pack left/right halves into one 32-bit register instead of symmetric bank access.
