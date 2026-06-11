# Research: sources/bpf-next/drivers/gpu/drm/i915/gvt/edid.h

Source group: `group-001686-764232cd00dc`
Grouped report: `Docs/researches/groups/group-001686-764232cd00dc_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gvt/edid.h`
- Purpose: defines the EDID/I2C emulation state carried inside each vGPU.
- Important symbols: `EDID_SIZE`, `EDID_ADDR`, `struct intel_vgpu_edid_data`, `enum gmbus_cycle_type`, `enum gvt_gmbus_phase`, `struct intel_vgpu_i2c_gmbus`, `struct intel_vgpu_i2c_aux_ch`, `enum i2c_state`, and `struct intel_vgpu_i2c_edid`.
- Dependencies: only pulls `linux/types.h` plus forward declaration of `struct intel_vgpu`; implementation hooks are declared for GMBUS/AUX handlers and reset.
- Integration role: shared contract between `edid.c` and the wider GVT display state in `struct intel_vgpu_display`.
- Risks: comments note that not all hardware-visible registers/phases are modeled; `port` is `unsigned int` but reset uses `-1`, so code depends on consumers not treating it as a normal valid port without checking other flags.
- Study notes: the header’s comments document the intended hardware register model and are important for interpreting the simplified state machine in `edid.c`.
