# Research: sources/bpf-next/drivers/gpu/drm/amd/include/amd_shared.h

Source group: `group-001452-c9f29e5cf6e7`
Grouped report: `Docs/researches/groups/group-001452-c9f29e5cf6e7_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/amd_shared.h`
Purpose: central shared definitions for amdgpu device/IP-block management, power features, display feature/debug masks, and generic ASIC lifecycle hooks.

Important symbols/configuration: chip/APU flags (`enum amd_chip_flags`, `enum amd_apu_flags`), `enum amd_ip_block_type`, clock/power gating state enums, large CG/PG feature bitsets, powerplay feature mask enum `PP_FEATURE_MASK`, display feature/debug masks (`DC_FEATURE_MASK`, `DC_DEBUG_MASK`), and the core callback vtable `struct amd_ip_funcs`.

Dependencies: `<drm/amd_asic_type.h>`, `<drm/drm_print.h>`, forward declaration of `struct amdgpu_ip_block`, and external `enum amd_dpm_forced_level`.

Integration role: this is a foundational cross-subsystem contract. `amd_ip_funcs` defines the lifecycle ordering and control surface every IP block implementation plugs into for init, suspend/resume, reset, gating, and state dump operations.

Risks: many enums and masks here are policy-facing kernel/module parameters, so value stability matters. `amd_ip_funcs` contains many optional hooks; callers must null-check consistently. The comments establish sequencing expectations, so IP block implementations that violate them can destabilize global init/suspend flows.

Study notes: the most important conceptual piece is the IP-block model: the driver builds an ordered list of functional blocks and drives them through these generic hooks for chip-wide state changes.
