# Research: sources/bpf-next/drivers/gpu/drm/radeon/cikd.h

Source group: `group-001775-db5efca7d102`
Grouped report: `Docs/researches/groups/group-001775-db5efca7d102_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/cikd.h`
- Large primary register/opcode definition header for CIK/CI/KV-class GPUs, spanning power management, PCIe, VM, interrupt handling, graphics pipeline state, PM4 packet encoding, SDMA packet encoding, and multimedia blocks.
- Important symbols include golden config constants, thousands of MMIO register offsets and bit masks, PM4 helpers (`PACKET0`, `PACKET3`, packet opcodes), SDMA packet helpers (`SDMA_PACKET`, `SDMA_OPCODE_*`), VM register definitions, reset bits, and ring/queue register layouts.
- Dependency model is pure macro export: it expects includers to use the constants with generic register-access helpers and driver data structures; this file itself contains no logic.
- Integration role is foundational ABI documentation-in-code: most CIK implementation files will depend on this header to build legal command streams and program blocks consistently.
- Risks are scale and duplication: the file is huge, hardware-family-specific, contains duplicate `CP_MEC_CNTL` definitions, and mixes multiple domains, which increases maintenance cost and the chance of stale or inconsistent constants.
- Study note: treat this as the authoritative dictionary for packet fields and registers referenced from implementation files like `cik_sdma.c`; the PM4 and SDMA opcode sections near the end are especially valuable for command-stream analysis.
