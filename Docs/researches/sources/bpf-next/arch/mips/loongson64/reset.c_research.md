# Research: sources/bpf-next/arch/mips/loongson64/reset.c

Source group: `group-000792-f825c876a8c4`
Grouped report: `Docs/researches/groups/group-000792-f825c876a8c4_research.md`

## `sources/bpf-next/arch/mips/loongson64/reset.c`
Purpose: firmware-based restart/poweroff registration plus kexec/kdump argument staging. It registers sys-off handlers using `loongson_sysconf.{restart_addr,poweroff_addr}` and, under `CONFIG_KEXEC_CORE`, prepares argv/envp buffers, fixes `fw_arg1`, and sets machine kexec/crash hooks. Risk: kexec paths assume fixed safe physical addresses and bootloader-like argument layout, making them ABI-sensitive.
