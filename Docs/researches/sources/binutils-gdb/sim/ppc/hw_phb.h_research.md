# Research: sources/binutils-gdb/sim/ppc/hw_phb.h

Source group: `group-000639-98fbb20f9c38`
Grouped report: `Docs/researches/groups/group-000639-98fbb20f9c38_research.md`

## `sources/binutils-gdb/sim/ppc/hw_phb.h`
- Purpose: small shared definitions for the PCI host bridge model.
- Important symbols: `hw_phb_spaces` enumerates bridge-visible spaces (`memory`, `I/O`, `config`, `special`); `hw_phb_decode` extends attach types with `normal`, `subtractive`, and `master-abort` decode modes.
- Integration role: included by `hw_phb.c` and likely PCI-facing code to keep attach-space/decode-mode constants aligned.
- Risks/study notes: `hw_phb_decode` is tied numerically to `attach_callback`; that coupling means attach-type enum ordering outside this header matters.
