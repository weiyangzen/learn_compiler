# Research: sources/bpf-next/drivers/pci/vgaarb.c

Source group: `group-002964-3ab0c1be9f54`
Grouped report: `Docs/researches/groups/group-002964-3ab0c1be9f54_research.md`

## `sources/bpf-next/drivers/pci/vgaarb.c`
- Purpose: VGA arbitration core plus `/dev/vga_arbiter` userspace interface for coordinating legacy VGA IO/MEM decode ownership among multiple GPUs.
- Important symbols:
  - `struct vga_device`: tracks a VGA device’s current decode state, ownership, locks, bridge-control capability, and optional driver callback.
  - Global state: `vga_list`, `vga_default`, `vga_count`, `vga_decode_count`, `vga_wait_queue`, `vga_arbiter_used`.
  - Arbitration internals: `__vga_tryget()` steals/enables legacy resources across devices and bridges; `__vga_put()` releases locks lazily.
  - Public API: `vga_get()`, `vga_put()`, `vga_set_legacy_decoding()`, `vga_client_register()`, `vga_default_device()`, `vga_set_default_device()`, `vga_remove_vgacon()`.
  - Enumeration/defaulting: `vga_arbiter_add_pci_device()`, `vga_arbiter_del_pci_device()`, `vga_is_boot_device()`, bridge-sharing analysis.
  - Userspace char device parses text commands: `target`, `lock`, `trylock`, `unlock`, `decodes`; read reports current target state; poll wakes on global VGA-state changes.
- Dependencies: PCI core, console/vgacon infrastructure, ACPI/sysfb hints for boot-device selection, miscdevice, and PCI bus notifier events for hotplug/add/remove.
- Integration role: compatibility/security layer for old legacy VGA resources on multi-GPU systems, bridging kernel GPU drivers and userspace X/other consumers.
- Risks:
  - Arbitration merges IO and MEM when devices are on different bus segments because bridge VGA forwarding is coarse-grained.
  - Userspace protocol is ad hoc text parsing and has legacy quirks; correctness depends on per-file lock accounting cleanup.
  - Default-device selection is heuristic and platform-biased (firmware FB, legacy decode, integrated GPU, then others).
- Study notes: the distinction between `decodes`, `owns`, and `locks` is central: decode ability, currently enabled routing, and currently reserved ownership are separate states.
