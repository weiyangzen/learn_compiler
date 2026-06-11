# Research: sources/bpf-next/drivers/tty/hvc/hvc_riscv_sbi.c

Source group: `group-003373-98b8a6bb7f1f`
Grouped report: `Docs/researches/groups/group-003373-98b8a6bb7f1f_research.md`

## `sources/bpf-next/drivers/tty/hvc/hvc_riscv_sbi.c`
- Purpose: minimal RISC-V SBI HVC backend.
- Important symbols/configuration: two backend op tables, `hvc_sbi_v01_ops` for legacy SBI console and `hvc_sbi_dbcn_ops` for debug console extension.
- Dependencies: `sbi_console_putchar/getchar`, `sbi_debug_console_write/read`, `sbi_debug_console_available`, and HVC core allocation/instantiation.
- Integration role: picks the debug-console extension when present, otherwise falls back to SBI v0.1 if enabled, always on slot/vterm 0.
- Risks and study notes: single-device design only; no IRQ/notifier/flush support; behavior depends entirely on firmware polling primitives.
