# Research: sources/bpf-next/arch/sparc/include/asm/obio.h

Source group: `group-000885-f27035c29bb5`
Grouped report: `Docs/researches/groups/group-000885-f27035c29bb5_research.md`

## `sources/bpf-next/arch/sparc/include/asm/obio.h`
- Purpose: sun4d on-board I/O physical layout constants and low-level helpers for bus watcher/cache-controller access.
- Key symbols/config: CSR/ECSR/BW/BB/CC base calculations, status bits, and inline helpers like `bw_get_intr_mask()`, `bw_set_prof_limit()`, `cc_get_ipen()`, `cc_set_imsk()`, `cc_set_igen()`.
- Dependencies/integration: used by sun4d interrupt, timer, boot-bus, and cache-controller support; relies on control/MXCC ASIs.
- Risks/study notes: all addresses assume the specific 36-bit PA layout described in comments; portability is effectively zero.
