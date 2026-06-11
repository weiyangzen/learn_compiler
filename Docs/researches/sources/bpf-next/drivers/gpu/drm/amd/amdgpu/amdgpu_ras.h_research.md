# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_ras.h

Source group: `group-001328-d22475b9937e`
Grouped report: `Docs/researches/groups/group-001328-d22475b9937e_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_ras.h`
- Purpose: public/internal interface definition for the AMDGPU RAS subsystem. It supplies block/error enums, state structures, helper macros, and function prototypes shared by core RAS logic, per-IP blocks, EEPROM code, and ACA/MCA integrations.
- Important configuration/symbols: `enum amdgpu_ras_block`, `enum amdgpu_ras_error_type`, `enum amdgpu_ras_error_query_mode`, `enum ras_event_type`, `AMDGPU_RAS_BLOCK_MASK`, `AMDGPU_RAS_FEATURES_SOCKETID_*`, `RAS_EVENT_LOG`, and `amdgpu_ras_mark_ras_event()`.
- Key data structures: `struct amdgpu_ras` is the per-device subsystem state; `struct ras_manager` is the per-block runtime object; `struct ras_err_data` aggregates counts and optional per-socket/die nodes; `struct ras_ih_data` buffers interrupt work; `struct amdgpu_ras_block_object` and `struct amdgpu_ras_block_hw_ops` define the plug-in contract for each IP block.
- Error-reporting model: supports aggregate counts (`ce/ue/de`) and source-aware accounting via `struct ras_err_node` / `struct ras_err_info` keyed by `amdgpu_smuio_mcm_config_info`.
- Integration surface: per-IP code registers block objects, advertises `hw_ops`, optionally provides interrupt callbacks, and then relies on exported helpers for feature enablement, querying, injection, reset, bad-page handling, poison requests, event logging, and late init/fini hooks.
- Dependencies: pulls in `ta_ras_if.h`, `amdgpu_ras_eeprom.h`, `amdgpu_smuio.h`, `amdgpu_aca.h`, Linux `kfifo`, `radix-tree`, debugfs, and list APIs.
- ABI/tooling relevance: enum ordering is effectively contract-sensitive because the `.c` file maps block IDs to strings, TA block IDs, bit positions, and object-array indexes. Packed/bitfield-oriented constants for register fields and EEPROM records must stay aligned with firmware/hardware layouts.
- Risks: the header mixes user-visible concepts, firmware translation helpers, and low-level runtime structures; changing enum order, feature-bit layout, packed structures, or function-pointer semantics can silently break persistence, TA calls, or per-IP implementations.
- Study notes: use this file as the glossary first. The most important threads are `ras_common_if` as the block identity, `amdgpu_ras_block_object` as the registration contract, and `amdgpu_ras` as the cross-cutting device state.
