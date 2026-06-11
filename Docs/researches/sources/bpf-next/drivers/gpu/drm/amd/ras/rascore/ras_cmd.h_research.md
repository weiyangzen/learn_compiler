# Research: sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_cmd.h

Source group: `group-001608-bce0a60e4778`
Grouped report: `Docs/researches/groups/group-001608-bce0a60e4778_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_cmd.h`
Purpose: common RAS command ABI definition.

Important symbols/configuration:
- Command ID ranges separate common, AMDGPU, MXGPU, and VF namespaces.
- `enum ras_cmd_id` defines the current common interface.
- `struct ras_cmd_ctx` is the packed wire/execution container with fixed input area and flexible output area.
- Numerous request/response structs define ABI for ECC queries, injection, bad pages, address translation, CPER export, batch traces, auto-update, address validity, retired-address conversion, and all-block ECC status.
- Constants like `RAS_CMD_MAX_IN_SIZE`, `RAS_CMD_MAX_BATCH_NUM`, `RAS_CMD_MAX_TRACE_NUM`, `MAX_RAS_BLOCK_NUM` constrain protocol payloads.

Dependencies:
- Includes `ras.h`, `ras_eeprom.h`, `ras_log_ring.h`, `ras_cper.h`.

Integration role:
- This is the command protocol contract shared across rascore, manager, VF transport, and likely userspace interfaces.

Risks:
- ABI is heavily size-sensitive due to packed structs and embedded fixed arrays.
- `ras_cmd_ctx` flexible-array layout means buffer sizing must be exact; many callers allocate page-sized envelopes.

Study notes:
- The interface supports both synchronous command/response and remote auto-updated shared-memory modes.
