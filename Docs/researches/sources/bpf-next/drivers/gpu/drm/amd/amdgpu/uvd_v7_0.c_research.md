# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/uvd_v7_0.c

Source group: `group-001362-962fb1c9343d`
Grouped report: `Docs/researches/groups/group-001362-962fb1c9343d_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/uvd_v7_0.c`
- SOC15 UVD 7.0 backend: multi-instance decode (`inst[]`), VM-only decode/encode rings, per-instance `me` routing, register-offset patching for nonzero instances, SR-IOV/MMSCH startup, and doorbell-backed encoder wptrs for VFs.
- Integrates with SOC15 register macros, per-instance IRQ client IDs, PSP firmware bookkeeping, MM scheduler tables, virtualization helpers, and harvest logic (notably Vega20 dual-instance handling); `hw_init` chooses `uvd_v7_0_start` or `uvd_v7_0_sriov_start` and then tests decode/encode rings per active instance.
- Risks/study notes: SR-IOV path is much more complex than bare-metal start, IRQ/clkgating state setters are mostly stubs, and instance/harvest offset handling is a prime area for subtle submission or interrupt-routing bugs.
