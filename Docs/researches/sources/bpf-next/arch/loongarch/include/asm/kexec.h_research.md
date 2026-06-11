# Research: sources/bpf-next/arch/loongarch/include/asm/kexec.h

Source group: `group-000747-afc08743298a`
Grouped report: `Docs/researches/groups/group-000747-afc08743298a_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/kexec.h`
Defines LoongArch kexec/kdump architecture policy and state. It sets all kexec memory limits to `-1UL`, describes control-page sizing, provides `crash_setup_regs()`, defines `kimage_arch` EFI/cmdline/system-table payload, and declares relocation/kexec entry artifacts. Integration is crash reboot and file-based kexec loading; study it with EFI/image headers.
