# Research: sources/bpf-next/drivers/firewire/core-card.c

Source group: `group-001286-e784f6af298b`
Grouped report: `Docs/researches/groups/group-001286-e784f6af298b_research.md`

## `sources/bpf-next/drivers/firewire/core-card.c`
- Purpose: card-level core logic: config ROM generation/update, card lifecycle, bus reset scheduling, bus manager contention, broadcast channel allocation, and dummy-driver fallback during removal.
- Important symbols: `fw_compute_block_crc()`, `fw_core_add/remove_descriptor()`, `fw_schedule_bus_reset()`, `fw_schedule_bm_work()`, `fw_card_initialize()`, `fw_card_add()`, `fw_core_remove_card()`, `fw_card_read_cycle_time()`. Internal globals `card_list`, `descriptor_list`, and `tmp_config_rom` drive shared config ROM synthesis.
- Dependencies: uses `struct fw_card_driver` callbacks from `core.h`, shared `fw_workqueue`, transaction helpers like `fw_run_transaction()`, node/device helpers, and tracepoints from `trace/events/firewire.h`.
- Integration role: this is the central bridge between controller-specific drivers and the generic FireWire stack. OHCI-like drivers provide hardware ops; this file sequences them with topology, transaction, and device management policies.
- Bus management details: `bm_work()` decides whether the local node should become bus manager/root, updates gap count via PHY config packets, and allocates broadcast channel 31 when acting as IRM.
- Risks: global `tmp_config_rom` is reused under `card_mutex`; callers must respect that serialization. `fw_card_read_cycle_time()` explicitly documents only best-effort `-ENODEV` detection because the driver pointer can change to the dummy driver after the initial check. Bus-manager logic has many race-sensitive state transitions around `generation`, `reset_jiffies`, and quirk detection.
- Study notes: config ROM generation increments the generation nibble modulo 14 plus 2; descriptor admission validates internal block lengths before inclusion. Removal swaps in a stack-local dummy driver template to avoid use-after-unload of controller callbacks.
