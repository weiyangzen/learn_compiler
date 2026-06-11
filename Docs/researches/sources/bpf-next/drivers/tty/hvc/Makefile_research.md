# Research: sources/bpf-next/drivers/tty/hvc/Makefile

Source group: `group-003372-22407aa47cf3`
Grouped report: `Docs/researches/groups/group-003372-22407aa47cf3_research.md`

## `sources/bpf-next/drivers/tty/hvc/Makefile`
Purpose: build map for hvc (hypervisor virtual console) backends and shared infrastructure.

Important symbols/configuration: `hvc_console.o` is built under `CONFIG_HVC_DRIVER`; `hvc_irq.o` under `CONFIG_HVC_IRQ`; platform backends include `hvc_vio.o`/`hvsi_lib.o`, `hvc_opal.o`, `hvsi.o`, `hvc_rtas.o`, `hvc_dcc.o`, `hvc_xen.o`, `hvc_iucv.o`, `hvc_udbg.o`, `hvc_riscv_sbi.o`, and `hvcs.o`.

Dependencies: pure Kbuild symbol-to-object mapping derived from `hvc/Kconfig`.

Integration role: this file is the concise index of which object implements each hvc Kconfig choice and which helpers (`hvsi_lib.o`) are shared.

Risks: shared helper reuse (`hvsi_lib.o`) means behavior can span multiple configs; understanding final linkage requires the selected symbol set from platform configuration.

Study notes: use as the navigation map when tracing any hvc option from Kconfig into code.
