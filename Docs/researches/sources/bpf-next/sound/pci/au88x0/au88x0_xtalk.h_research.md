# Research: sources/bpf-next/sound/pci/au88x0/au88x0_xtalk.h

Source group: `group-004238-9c5d04f4cbe7`
Grouped report: `Docs/researches/groups/group-004238-9c5d04f4cbe7_research.md`

## `sources/bpf-next/sound/pci/au88x0/au88x0_xtalk.h`
Purpose: XTALK public type/mode definitions and prototypes.

Important symbols/configuration: sizes `XTDLINE_SZ`, `XTGAINS_SZ`, `XTINST_SZ`; mode constants `XT_HEADPHONE`, `XT_SPEAKER0`, `XT_SPEAKER1`, `XT_DIAMOND`; array typedefs for gains, states, coefficients, and delay lines.

Dependencies: included by A3D code and XTALK implementation.

Integration role: the narrow API surface through which A3D setup drives XTALK.

Risks: duplicated prototype for `vortex_XtalkHw_ProgramPipe()`. Header comment/file name still says `cxtalk`, reflecting historical naming drift.

Study notes: only a minimal subset of XTALK functions is exposed; most programming detail stays private to the `.c` file.
