# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/api/sf.h

Source group: `group-002806-3177545d8fc6`
Grouped report: `Docs/researches/groups/group-002806-3177545d8fc6_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/api/sf.h`
- Purpose: Smart FIFO configuration ABI, exposing firmware state machine modes, scenario IDs, default watermarks, and per-scenario idle/aging timers.
- Important symbols/config: `enum iwl_sf_state`, `enum iwl_sf_scenario`, watermark defaults like `SF_W_MARK_*`, timer defaults for generic vs BSS operation, and `struct iwl_sf_cfg_cmd` with `watermark`, `long_delay_timeouts`, and `full_on_timeouts`.
- Dependencies/integration: minimal header-only dependency footprint; integrated where the driver tunes RXF/TXF behavior for throughput, latency, and coexistence modes.
- Risks: nearly all policy is encoded as magic numeric constants with implied timer granularity (“aligned to 32 uSec”); `SF_CFG_DUMMY_NOTIF_OFF` is a bare flag without local context; invalid state/timer combinations would be hard to detect from this header alone.
- Study notes: treat this as a policy table rather than executable logic; the interesting part is the state/scenario matrix, not the struct shape; compare the default timers against the BSS-specific timers to infer expected operating mode shifts.
