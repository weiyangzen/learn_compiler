# Research: sources/bpf-next/arch/parisc/include/asm/vdso.h

Source group: `group-000802-bad7ead6a785`
Grouped report: `Docs/researches/groups/group-000802-bad7ead6a785_research.md`

## `sources/bpf-next/arch/parisc/include/asm/vdso.h`
Purpose: vDSO symbol address helpers and version metadata.

Important symbols/configuration:
- Includes generated offset headers for 32-bit and/or 64-bit vDSO.
- `VDSO64_SYMBOL(tsk, name)` / `VDSO32_SYMBOL(tsk, name)` compute symbol addresses from `mm->context.vdso_base`.
- `VDSO_LBASE` is 0.
- `VDSO_VERSION_STRING` is `LINUX_6.11`.

Dependencies/integration:
- Tied to generated offset headers and per-mm context state.

Risks/study notes:
- Version string is ABI-significant for vDSO consumers.
- 32-bit helper returns `0UL` when unsupported.
