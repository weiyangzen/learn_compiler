# Research: sources/bpf-next/arch/x86/boot/compressed/kernel_info.S

Source group: `group-000900-30d3b435827e`
Grouped report: `Docs/researches/groups/group-000900-30d3b435827e_research.md`

## `sources/bpf-next/arch/x86/boot/compressed/kernel_info.S`
- Purpose: emits a small read-only `kernel_info` blob for boot-time metadata.
- Important symbols/configuration: `kernel_info`, `"LToP"` header, variable/total size fields, `SETUP_TYPE_MAX`.
- Dependencies/integration: includes `asm/bootparam.h`.
- Integration role: packages a compact structured metadata record into `.rodata.kernel_info`; visible content here is only the maximum allowed setup-data type and empty variable-length payload.
- Risks: consumers depend on fixed binary layout; currently no self-description beyond magic and sizes.
- Study notes: `kernel_info_var_len_data` is empty in this snapshot, so the blob mostly acts as a header/container.
