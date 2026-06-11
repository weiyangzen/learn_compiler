# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/flower/main.c

Source group: `group-002603-f7936d0db093`
Grouped report: `Docs/researches/groups/group-002603-f7936d0db093_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/flower/main.c`
- Purpose: top-level flower app implementation: app init/cleanup, representor lifecycle, feature negotiation, internal-port bookkeeping, netdev event dispatch, and app-type registration.
- Important symbols/configuration:
  - `app_flower` is the exported `nfp_app_type` vtable.
  - `NFP_FLOWER_ALLOWED_VER` gates firmware compatibility.
  - Internal non-repr port mapping uses `idr` with IDs `1..256`.
  - Feature negotiation via runtime symbols:
    - `_abi_flower_host_mask`
    - `_abi_flower_balance_sync_enable`
    - `_abi_flower_merge_hint_enable`
    - `_abi_flower_extra_features`
- Dependencies:
  - Broadly depends on NFP core/app/port/repr infrastructure, devlink eswitch, control-message handlers, tunnel configuration, LAG/QoS/metadata helpers.
- Integration role:
  - Entry point binding the flower-specific control plane to the generic NFP app framework.
  - Owns creation/reification of physical/PF/VF representors and activation of optional features like LAG and flow merge.
- Risks:
  - Firmware/runtime-symbol compatibility is strict; wrong version or missing required BARs abort init.
  - Representor creation and firmware reify acknowledgments are tightly ordered; failures require careful cleanup.
  - Internal port ID lifetime must track unregister events for non-repr offloads.
  - MTU-change path waits for firmware ack and can fail asynchronously.
- Study notes:
  - `nfp_flower_init()` is the best single overview of required firmware capabilities and feature negotiation.
  - `nfp_flower_dev_get()` and `nfp_flower_get_port_id_from_netdev()` are the key port-ID translation points used throughout flower.
  - `app_flower` shows how all the per-file pieces plug into the larger NFP app framework.
