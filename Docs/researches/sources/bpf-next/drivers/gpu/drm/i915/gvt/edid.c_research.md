# Research: sources/bpf-next/drivers/gpu/drm/i915/gvt/edid.c

Source group: `group-001686-764232cd00dc`
Grouped report: `Docs/researches/groups/group-001686-764232cd00dc_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gvt/edid.c`
- Purpose: emulates guest EDID reads for a vGPU over two transport paths: legacy GMBUS MMIO (`PCH_GMBUS0-3`) and DP AUX channel I2C-over-AUX.
- Important symbols: `edid_get_byte()` enforces read sequencing and bounds against `EDID_SIZE`; `gmbus0_mmio_write()` selects a port and marks EDID availability; `gmbus1_mmio_write()` interprets cycle type, byte count, index mode, and stop semantics; `gmbus3_mmio_read()` returns up to 4 EDID bytes and advances the emulated phase; `intel_gvt_i2c_handle_aux_ch_write()` handles AUX control/data writes and returns ACK/data; `intel_vgpu_init_i2c_edid()` resets the whole emulation state.
- Dependencies: relies on `struct intel_vgpu.display.i2c_edid`, virtual MMIO accessors `vgpu_vreg*`, port helpers such as `intel_vgpu_has_monitor_on_port()`, `intel_vgpu_port_is_dp()`, and many hardware bit definitions from DRM/i915 display headers.
- Integration role: sits on the MMIO emulation path for guest display probing, translating guest register traffic into reads from per-port virtual EDID blobs and updating status bits the guest driver expects.
- Risks: sequencing is deliberately narrow and EDID-only; unsupported target addresses are mostly ignored, `gmbus3_mmio_write()` is treated as a warning path, several behaviors are approximated for virtualization (“HW always ready”, collapsed stop timing), and AUX write/index flows are explicitly incomplete.
- Study notes: track state transitions through `intel_vgpu_i2c_edid.state`, `gmbus.phase`, `target_selected`, and `edid_available`; the file is easiest to read as two finite-state machines sharing one EDID cursor.
