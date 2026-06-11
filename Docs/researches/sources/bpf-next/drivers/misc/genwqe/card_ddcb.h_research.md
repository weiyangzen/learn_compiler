# Research: sources/bpf-next/drivers/misc/genwqe/card_ddcb.h

Source group: `group-002304-ef2de321089c`
Grouped report: `Docs/researches/groups/group-002304-ef2de321089c_research.md`

## `sources/bpf-next/drivers/misc/genwqe/card_ddcb.h`
- Purpose: ABI-like definition of the GenWQE Device Driver Control Block and scatter-gather entries, plus the interlock/CRC constants that both software and hardware must agree on.
- Important symbols/configuration: packed `struct ddcb` is big-endian and overlays old `__asiv[104]` with new ATS-aware `{ ats_64, asiv[96] }`; `DDCB_*_BE32` encode SHI/HSI bit operations in 32-bit compare-and-swap form; `ICRC_LENGTH(n)` and `VCRC_LENGTH(n)` drive checksum coverage.
- Dependencies/integration: included by queue code, char-device fixup code, debugfs dumps, and any command-building code. `struct sg_entry` plus `SG_CHAINED/SG_DATA/SG_END_LIST` are consumed by SGL setup in `card_utils.c`.
- Risks/study notes: this header is hardware contract material. Packed layout, mixed unions, endian annotations, and ATS/legacy dual format mean any field offset mistake would corrupt device communication.
