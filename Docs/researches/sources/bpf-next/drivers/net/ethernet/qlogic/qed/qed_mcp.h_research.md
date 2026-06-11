# Research: sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_mcp.h

Source group: `group-002620-81a9cdaefd4f`
Grouped report: `Docs/researches/groups/group-002620-81a9cdaefd4f_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_mcp.h`
- Purpose: public MCP-facing header for the qed driver. It defines the driver-visible MCP state structures, link/NVM/resource-lock abstractions, mailbox parameter container, enums, helpers, and exported MCP API.
- Important symbols:
  - Link model: `struct qed_mcp_link_params`, `struct qed_mcp_link_state`, `struct qed_mcp_link_capabilities`, plus extended-speed and EEE/FEC-related masks.
  - Driver/MFW shared state: `struct qed_mcp_info` with mailbox addresses, sequences, capabilities, link state, function info, mailbox shadows, debug sequence, and unload/event flags.
  - Mailbox wrapper: `struct qed_mcp_mb_params` with source/destination buffers, sizes, response fields, and flags `QED_MB_FLAG_CAN_SLEEP` / `QED_MB_FLAG_AVOID_BLOCK`.
  - Resource locking API: `enum qed_resc_lock`, `struct qed_resc_lock_params`, `struct qed_resc_unlock_params`.
  - Exported control surface: `qed_mcp_cmd*()`, load/unload helpers, link getters/setters, NVM APIs, recovery hooks, resource APIs, capability queries, debug-data send, ESL status.
- Dependencies/configuration:
  - Includes `qed_hsi.h`, `qed_dev_api.h`, and Linux QED FCoE interfaces; it also relies on ABI types from `qed_mfw_hsi.h` in signatures and comments.
  - `MCP_PF_ID_BY_REL()` / `MCP_PF_ID()` encode chip-family-specific PF numbering, which the `.c` implementation uses for section indexing.
- Integration role:
  - Serves as the contract between the MCP implementation and the rest of the qed driver tree.
  - Keeps firmware-facing details mostly abstracted behind typed helpers while still exposing enough state for init, link management, recovery, and NVM consumers.
- Risks:
  - Comments still describe a “mutex” model for mailbox commands, but implementation uses spinlocks and mixed sleep/poll behavior; callers should trust code, not doc wording.
  - `qed_mcp_info` is not a pure opaque handle; external users can couple themselves to internal state fields.
  - Feature and speed masks are numerous and overlapping; mapping between “legacy” and “extended” speed capability fields needs care.
- Study notes:
  - Read this header alongside `qed_mcp.c`: almost every exported function here has a direct implementation there.
  - `qed_mcp_info` is the core runtime object; understanding its fields makes the rest of the implementation much easier.
  - For firmware ABI meaning of bitfields and payload structs, immediately cross-reference `qed_mfw_hsi.h`.
