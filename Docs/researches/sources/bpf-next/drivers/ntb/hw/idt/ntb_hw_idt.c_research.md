# Research: sources/bpf-next/drivers/ntb/hw/idt/ntb_hw_idt.c

Source group: `group-002928-d56f44fbeb7c`
Grouped report: `Docs/researches/groups/group-002928-d56f44fbeb7c_research.md`

## `sources/bpf-next/drivers/ntb/hw/idt/ntb_hw_idt.c`
Implements the full IDT PCIe switch NTB driver: PCI probe/remove, MMIO/global-register access, NTB link management, memory windows, doorbells, messages, hwmon temperature exposure, IRQ handling, and DebugFS introspection.

- Core register access is split between local config-space helpers `idt_nt_read`/`idt_nt_write` and global-space helpers `idt_sw_read`/`idt_sw_write`; global access serializes through `gasa_lock` because the switch exposes a shared address/data window (`IDT_NT_GASAADDR`/`IDT_NT_GASADATA`).
- Static tables `ntdata_tbl`, `portdata_tbl`, and `partdata_tbl` are the driver’s hardware map abstraction; most runtime logic indexes through these instead of hardcoding register offsets.
- NTB topology discovery is done by `idt_scan_ports`, which reads local port/partition from capability and global status registers, then builds `peers[]`, `port_idx_map[]`, and `part_idx_map[]`.
- Link bring-up/teardown uses `idt_ntb_local_link_enable`/`idt_ntb_local_link_disable`: enable completion translation, populate/clear NT mapping table entries, and signal peers via global-signal status. `idt_ntb_link_is_up` combines local and per-peer checks.
- Memory-window support is configuration-driven rather than negotiated: `idt_scan_mws` walks BAR setup registers, infers direct vs LUT windows, and computes alignments/sizes. Translation programming is split between direct BAR programming and LUT entry programming in `idt_ntb_peer_mw_set_trans`.
- Doorbells and messages map onto the Linux NTB API with one shared interrupt source. `idt_db_isr` and `idt_msg_isr` only notify NTB core; status/clear semantics remain register-driven and partly level-trigger-like.
- Temperature support is exposed through hwmon sysfs attributes (`temp1_input`, history, offset, reset). Conversion helpers encode/decode the device’s 0:7:1 temperature format.
- IRQ setup allocates a single vector and installs only a threaded handler `idt_thread_isr`; it dispatches on `IDT_NT_NTINTSTS` bits to message/doorbell/switch-event handlers.
- Integration role: registers `idt_ntb_ops` with the NTB core, binds via `pci_driver`, optionally creates a per-device DebugFS info file, and registers hwmon on the same PCI function.
- Risks: `idt_pci_probe` discards the return value of `idt_scan_ports`, so “no active peer found” does not abort probe; later subsystems may run with an unusable peer topology. Shared-register programming relies on correct lock discipline; the comments warn against concurrent plain writes around read-modify-write helpers. DebugFS message reporting falls back invalid source partitions to peer index 0, which can hide routing/configuration issues.
- Study notes: read this file alongside the header macros/tables first; the runtime logic is mostly “decode header constants, then program register blocks under small spinlocks.”
