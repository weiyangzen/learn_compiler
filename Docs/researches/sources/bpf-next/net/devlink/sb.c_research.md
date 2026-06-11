# Research: sources/bpf-next/net/devlink/sb.c

Source group: `group-004055-d11aa960f609`
Grouped report: `Docs/researches/groups/group-004055-d11aa960f609_research.md`

## `sources/bpf-next/net/devlink/sb.c`
- Purpose: implements devlink shared-buffer (SB) objects and netlink operations for SB info, pool info/config, per-port pool thresholds, TC-pool bindings, and occupancy snapshot/max-clear controls.
- Important symbols/config:
  - `struct devlink_sb` stores SB dimensions: total size, ingress/egress pool counts, ingress/egress TC counts.
  - Lookup/parsing helpers validate SB index, pool index, pool type, threshold type, and TC index.
  - Serialization helpers:
    - `devlink_nl_sb_fill()`
    - `devlink_nl_sb_pool_fill()`
    - `devlink_nl_sb_port_pool_fill()`
    - `devlink_nl_sb_tc_pool_bind_fill()`
  - Netlink handlers cover `SB_GET`, `SB_POOL_GET/SET`, `SB_PORT_POOL_GET/SET`, `SB_TC_POOL_BIND_GET/SET`, `SB_OCC_SNAPSHOT`, `SB_OCC_MAX_CLEAR`.
  - Registration APIs: `devl_sb_register/unregister()` plus locking wrappers.
- Dependencies: `devl_internal.h`, driver `devlink_ops` callbacks like `sb_pool_get`, `sb_port_pool_get/set`, `sb_tc_pool_bind_get/set`, occupancy getters.
- Integration role:
  - Acts as the runtime implementation behind the many SB policies declared in generated netlink code.
  - Device drivers provide the actual pool/bind/occupancy semantics; this file handles object lookup, validation, and netlink marshalling.
- Risks:
  - Many dump paths iterate Cartesian products of SBs, ports, pools, or TCs; state cursor correctness is important for large dumps.
  - Occupancy fields are optional and silently omitted on `-EOPNOTSUPP`.
  - Validation is local to counts and enum values; deeper hardware constraints are delegated to driver callbacks.
- Study notes: read in layers: SB object registration first, then pool APIs, then per-port and TC-binding APIs; they reuse the same index/type parsing patterns.
