# Research: sources/bpf-next/drivers/media/platform/samsung/s5p-mfc/regs-mfc.h

Source group: `group-002213-198976c40c40`
Grouped report: `Docs/researches/groups/group-002213-198976c40c40_research.md`

## `sources/bpf-next/drivers/media/platform/samsung/s5p-mfc/regs-mfc.h`
- Purpose: original MFC v5.1 register map and constants, including shared-memory offsets, two-port memory model details, codec IDs, command IDs, and v5 buffer sizing.
- Important symbols: `S5P_FIMV_HOST2RISC_*`, `S5P_FIMV_RISC2HOST_*`, decoder/encoder SI registers, status bitfields, shared-memory crop/tag offsets, `MFC_OFFSET_SHIFT`, `MFC_VERSION`, `MFC_NUM_PORTS`.
- Dependencies/integration: included directly by `s5p_mfc_common.h`; also provides dummy compatibility definitions so common code can compile against v5 and v6+.
- Risks/study notes: many symbolic names overlap conceptually with v6+ but not numerically; the compatibility `-1` dummies are a clue that higher-level code must guard version-specific access carefully.
