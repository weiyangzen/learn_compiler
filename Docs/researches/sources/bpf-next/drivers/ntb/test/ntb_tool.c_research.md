# Research: sources/bpf-next/drivers/ntb/test/ntb_tool.c

Source group: `group-002929-cea29a979795`
Grouped report: `Docs/researches/groups/group-002929-cea29a979795_research.md`

## `sources/bpf-next/drivers/ntb/test/ntb_tool.c`
- **Purpose:** General-purpose NTB debugfs tool exposing link, doorbell, scratchpad, message, and memory-window operations directly to userspace for ad hoc testing and scripting.
- **Important symbols/config:** `struct tool_ctx` models the local device plus peer-specific wrappers. `struct tool_mw`, `tool_msg`, and `tool_spad` abstract inbound/outbound resources. Many `tool_*_fops` provide uniform read/write wrappers over NTB ops.
- **Dependencies:** Uses NTB core APIs broadly, DMA-coherent allocation for inbound MWs, `ioremap_wc()` for outbound MWs, debugfs, waitqueues for event blocking, and proc-like text parsing helpers.
- **Integration role:** Exposes almost the whole visible NTB API surface in a filesystem-shaped debugger. The probe path initializes peer/resource descriptor arrays, binds NTB context callbacks, and then creates per-device/per-peer debugfs hierarchies.
- **Risks:** This is intentionally low-level and trusts userspace input. Memory-window translation setup and peer MW mapping allow arbitrary-sized mappings subject only to NTB alignment/limits. Some file mode choices in `tool_setup_dbgfs()` look inconsistent with implemented operations (`peer/link` and `peer/link_event` use write-only semantics with `0200`), so usability depends on knowing the intended commands.
- **Study notes:** Use as an API index: each file operation roughly corresponds to an NTB primitive. MW handling (`tool_setup_mw`, `tool_setup_peer_mw`) is especially useful for understanding inbound vs outbound translation semantics.
