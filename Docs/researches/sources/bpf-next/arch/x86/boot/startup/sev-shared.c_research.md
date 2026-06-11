# Research: sources/bpf-next/arch/x86/boot/startup/sev-shared.c

Source group: `group-000901-0bb49b419a31`
Grouped report: `Docs/researches/groups/group-000901-0bb49b419a31_research.md`

## `sources/bpf-next/arch/x86/boot/startup/sev-shared.c`
Large shared SEV/SNP support body included into both compressed boot and startup/runtime code, covering guest termination, GHCB hypervisor feature discovery, SVSM call plumbing, CPUID-table copying and postprocessing, early `#VC` handling without a GHCB page, CC blob lookup from `setup_data`, and page-state transition helpers. It is a major integration layer across boot stages, and the main study note is that inclusion-based sharing plus `__BOOT_COMPRESSED` conditionals let one codebase serve both the decompressor and the startup kernel with slightly different helper bindings.
