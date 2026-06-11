# Research: sources/bpf-next/sound/pci/au88x0/au88x0_a3ddata.c

Source group: `group-004238-9c5d04f4cbe7`
Grouped report: `Docs/researches/groups/group-004238-9c5d04f4cbe7_research.md`

## `sources/bpf-next/sound/pci/au88x0/au88x0_a3ddata.c`
Purpose: Static default datasets for A3D initialization and passthrough programming.

Important symbols/configuration: zero and impulse HRTFs (`A3dHrirZeros`, `A3dHrirImpulse`), test HRTFs, zero ITD delay-line, and default track constants `GainTCDefault`, `ItdTCDefault`, `HrtfTCDefault`, `CoefTCDefault`.

Dependencies: textually included into `au88x0_a3d.c`, so these are private file-scope constants rather than exported symbols.

Integration role: provides the canonical reset/passthrough coefficients used by `a3dsrc_ZeroState()` and `a3dsrc_ProgramPipe()`.

Risks: textual inclusion via `.c` is unusual and couples build structure tightly. Several arrays are marked `__maybe_unused`, suggesting partially reverse-engineered/test-only data.

Study notes: `A3dHrirImpulse` is the key identity-transfer dataset; using it for both ears is how passthrough is approximated.
