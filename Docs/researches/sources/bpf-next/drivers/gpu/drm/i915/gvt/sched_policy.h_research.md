# Research: sources/bpf-next/drivers/gpu/drm/i915/gvt/sched_policy.h

Source group: `group-001687-8ac20433e6e2`
Grouped report: `Docs/researches/groups/group-001687-8ac20433e6e2_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gvt/sched_policy.h`
Purpose: public scheduler-policy interface for global GVT and per-vGPU lifecycle hooks.

Important symbols/configuration: `struct intel_gvt_sched_policy_ops` plus init/clean/start/stop/kick function prototypes.

Dependencies/integration: used by `sched_policy.c` and by core GVT lifecycle code in `kvmgt.c` and vGPU setup/teardown paths.

Risks: only one concrete policy is visible here, but the ops table suggests pluggability; consumers must assume callbacks may sleep because implementation uses mutexes and timers.

Study notes: this header defines the policy seam; the rest of the scheduler framework hangs off these ops.
