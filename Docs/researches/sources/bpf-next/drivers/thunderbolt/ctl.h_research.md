# Research: sources/bpf-next/drivers/thunderbolt/ctl.h

Source group: `group-003368-f77714e8f2b3`
Grouped report: `Docs/researches/groups/group-003368-f77714e8f2b3_research.md`

## `sources/bpf-next/drivers/thunderbolt/ctl.h`
- Purpose: public header for the control-channel subsystem and config request API.
- Important symbols: opaque `struct tb_ctl`; callback type `event_cb`; `struct tb_cfg_result`, `struct ctl_pkg`, `struct tb_cfg_request`; helper inlines `tb_cfg_get_route()` and `tb_cfg_make_header()`; prototypes for control channel lifecycle and config read/write/reset/ack APIs.
- Dependencies: `kref`, userspace-visible `linux/thunderbolt.h`, local `nhi.h` and `tb_msgs.h`.
- Integration role: contract consumed by the rest of the Thunderbolt driver for serialized config transactions and event handling.
- Risks: `tb_cfg_request` is intentionally generic; callers must provide correct `match`/`copy` hooks and response sizing, or memory/protocol handling will break. `tb_cfg_make_header()` warns on route overflow because `route_hi` is not full 32 bits.
- Study notes: `result.err` convention is tri-state: negative errno for transport/internal failure, `0` success, `1` Thunderbolt protocol error with `tb_error` populated.
