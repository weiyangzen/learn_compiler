# Research: sources/bpf-next/arch/mips/mobileye/vmlinux.its.S

Source group: `group-000794-8bf78340021e`
Grouped report: `Docs/researches/groups/group-000794-8bf78340021e_research.md`

## `sources/bpf-next/arch/mips/mobileye/vmlinux.its.S`
- Purpose: generic FIT image template for a MIPS kernel payload.
- Important symbols/config: macros `KERNEL_NAME`, `ADDR_CELLS`, `VMLINUX_BINARY`, `VMLINUX_COMPRESSION`, `VMLINUX_LOAD_ADDRESS`, `VMLINUX_ENTRY_ADDRESS`, and `ADDR_BITS` shape the emitted DTS. Provides a default config with only a `kernel` image.
- Dependencies/integration: intended as a preprocessed ITS source; board-specific fragments like `board-epm5.its.S` extend configurations.
- Risks/study notes: correctness depends entirely on macro expansion from the build system.
