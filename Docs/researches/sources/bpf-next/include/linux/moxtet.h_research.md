# Research: sources/bpf-next/include/linux/moxtet.h

Source group: `group-003788-99ed5c8cc96b`
Grouped report: `Docs/researches/groups/group-003788-99ed5c8cc96b_research.md`

## `sources/bpf-next/include/linux/moxtet.h`
- Bus/driver API for the Turris MOX module configuration bus.
- Important symbols: module IDs (`enum turris_mox_module_id`), controller state `struct moxtet`, driver wrapper `struct moxtet_driver`, child device `struct moxtet_device`, and registration macros like `module_moxtet_driver`.
- Integration role: provides a small custom bus with IRQ-domain support, per-module devices, and read/write helpers for module communication.
- Risks/study notes: device/module topology is fixed-size (`TURRIS_MOX_MAX_MODULES`, `MOXTET_NIRQS`), so bounds and mapping logic matter. IRQ masking/existence bookkeeping sits inside the controller struct, implying bus-specific interrupt routing complexity.
