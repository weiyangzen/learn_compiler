# Research: sources/bpf-next/include/linux/misc_cgroup.h

Source group: `group-003784-d3637f64b641`
Grouped report: `Docs/researches/groups/group-003784-d3637f64b641_research.md`

## `sources/bpf-next/include/linux/misc_cgroup.h`
Purpose: API for the miscellaneous cgroup controller that tracks limited host resources not covered by dedicated controllers.

Important symbols/configuration:
- `enum misc_res_type` is config-dependent and currently covers SEV/SEV-ES and TDX capacities when enabled, ending with `MISC_CG_RES_TYPES`.
- Under `CONFIG_CGROUP_MISC`, `struct misc_res` tracks `max`, `watermark`, `usage`, and event counters.
- `struct misc_cg` embeds `cgroup_subsys_state`, event files, and a `res[]` array indexed by resource type.
- APIs: `misc_cg_set_capacity`, `misc_cg_try_charge`, `misc_cg_uncharge`, plus small helpers `css_misc`, `get_current_misc_cg`, `put_misc_cg`.

Dependencies: cgroup core when enabled, atomic64, current task CSS lookup. Without config, all interfaces degrade to no-op/success or `NULL`.

Integration role: lets subsystems charge resource usage against the current or specified misc cgroup and export events to cgroupfs.

Risks:
- The enum is build-config-sensitive; code persisting or externally exposing raw indices would be fragile.
- Stubbed-out no-op behavior under `!CONFIG_CGROUP_MISC` means callers must not assume charging actually enforces anything.
- `get_current_misc_cg()` increments a reference; missing `put_misc_cg()` would leak CSS refs.

Study notes: the public API is intentionally tiny; most policy and file operations are hidden elsewhere. This header mostly shows how subsystems should participate.
