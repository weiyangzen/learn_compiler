# Research: sources/bpf-next/drivers/usb/early/ehci-dbgp.c

Source group: `group-003412-80c6ed1359e2`
Grouped report: `Docs/researches/groups/group-003412-80c6ed1359e2_research.md`

## `sources/bpf-next/drivers/usb/early/ehci-dbgp.c`
- Purpose: standalone early-boot/early-printk EHCI debug-port driver, with optional KGDB transport support.
- Important symbols/configuration: early PCI probing (`find_dbgp()`), BIOS handoff, EHCI startup/reset, debug-port claim/setup (`_dbgp_external_startup()`), packet-level helpers (`dbgp_bulk_write/read()`, `dbgp_control_msg()`), early console `early_dbgp_console`, exported reset/startup helpers, and KGDB hooks guarded by `CONFIG_KGDB`.
- Dependencies: raw PCI config access, fixmap mapping, EHCI register layouts, USB request descriptors/PIDs, optional USB/KGDB/Xen hooks.
- Integration role: provides a pre-host-stack path to print kernel logs or speak GDB remote protocol over an EHCI debug device, even if normal USB drivers are absent.
- Risks: extremely hardware-specific and timing-sensitive; it manipulates controller ownership, resets ports, and can mark the debug channel unsafe after timeout/unplug. Many paths assume direct control over EHCI state before the normal host stack takes over.
- Study notes: this is not a generic EHCI driver; it is a tiny transport stack built around the debug port. The console path chunks output into 8-byte packets and rewrites `\n` to CRLF.
