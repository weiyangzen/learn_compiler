# Research: sources/bpf-next/include/linux/platform_data/x86/intel_pmc_ipc.h

Source group: `group-003801-0ac0f18c240f`
Grouped report: `Docs/researches/groups/group-003801-0ac0f18c240f_research.md`

## `sources/bpf-next/include/linux/platform_data/x86/intel_pmc_ipc.h`
Purpose: inline ACPI-backed IPC mailbox accessor for Intel PMC. Key symbols: command/subcommand constants, `pmc_ipc_cmd`, `pmc_ipc_rbuf`, and inline `intel_pmc_ipc()`. Depends on ACPI and cleanup helpers; integration role is providing a convenient, protocol-specific wrapper around ACPI `\IPCS`. Risks/study: this header contains executable logic and protocol validation, including fixed argument/package sizes and `CONFIG_ACPI` fallback to `-ENODEV`.
