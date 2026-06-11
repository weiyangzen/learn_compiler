# Research: sources/bpf-next/drivers/net/fjes/fjes_debugfs.c

Source group: `group-002680-96c9e09a49b1`
Grouped report: `Docs/researches/groups/group-002680-96c9e09a49b1_research.md`

## `sources/bpf-next/drivers/net/fjes/fjes_debugfs.c`
- Purpose: Debugfs reporting for per-endpoint status.
- Important symbols/config: `fjes_debug_root`, `ep_status_string[]`, `fjes_dbg_status_show`, `fjes_dbg_adapter_init/exit`, `fjes_dbg_init/exit`. Entire file is under `CONFIG_DEBUG_FS`.
- Dependencies: Uses debugfs/seq_file plus hardware helpers `fjes_hw_get_partner_ep_status`, `fjes_hw_epid_is_same_zone`, `fjes_hw_epid_is_shared`.
- Integration role: Exposes a read-only `status` file under a per-adapter directory for inspecting endpoint sharing/zone state.
- Risks:
  - Output indexes from `0` to `max_epid - 1`; any hardware-side out-of-range status would show as a bogus array index in `ep_status_string`.
  - No locking around live hardware/shared-memory reads; debug output may race state changes.
- Study notes: The `status` view is a compact summary of the endpoint-sharing protocol used throughout `fjes_main`/`fjes_hw`.
