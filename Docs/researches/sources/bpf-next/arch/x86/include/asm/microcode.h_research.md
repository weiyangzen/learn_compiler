# Research: sources/bpf-next/arch/x86/include/asm/microcode.h

Source group: `group-000915-8e9755588170`
Grouped report: `Docs/researches/groups/group-000915-8e9755588170_research.md`

## `sources/bpf-next/arch/x86/include/asm/microcode.h`
- Purpose: public x86 microcode loading/query interface, with Intel microcode header layout and revision helpers.
- Key symbols/config: `struct cpu_signature`, `struct ucode_cpu_info`, load/resume APIs gated by `CONFIG_MICROCODE`, Intel `struct microcode_header_intel`, `intel_microcode_get_datasize()`, `intel_get_microcode_revision()`, late-loading static key `microcode_nmi_handler_enable`.
- Dependencies/integration: uses MSR helpers and CPUID; integrates with BSP/AP init, NMI handling, and Intel IFS-facing code.
- Risks: revision fetch sequence is architecture-defined (`write MSR_IA32_UCODE_REV=0`, CPUID(1), then read back); layout of Intel header must match firmware blob format.
- Study notes: this header is both a loader API and a firmware-format contract.
