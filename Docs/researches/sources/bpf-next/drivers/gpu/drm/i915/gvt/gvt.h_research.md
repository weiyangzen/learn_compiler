# Research: sources/bpf-next/drivers/gpu/drm/i915/gvt/gvt.h

Source group: `group-001686-764232cd00dc`
Grouped report: `Docs/researches/groups/group-001686-764232cd00dc_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gvt/gvt.h`
- Purpose: umbrella internal header for Intel GVT, wiring together per-vGPU state, per-device state, resource sizing, MMIO helpers, and cross-module APIs.
- Important symbols: `struct intel_gvt_device_info`, `intel_vgpu`, `intel_gvt`, `intel_vgpu_submission`, `intel_vgpu_display`, `intel_vgpu_gtt`, `intel_gvt_firmware`; GM/aperture/hidden-range macros; virtual register accessors `vgpu_vreg*`; GPA helpers `intel_gvt_read_gpa()` / `intel_gvt_write_gpa()`; MMIO attribute flags `F_*`.
- Dependencies: pulls in many subsystem headers from this directory (`edid.h`, `execlist.h`, `fb_decoder.h`, `gtt.h`, scheduler/MMIO/display support) plus VFIO, mdev, KVM page tracking, and i915 GT/display headers.
- Integration role: central contract tying the visible files together. `edid.c`, `execlist.c`, `fb_decoder.c`, `firmware.c`, and `gtt.c` all operate on fields declared here.
- Risks: this header is dense and highly coupled; macros such as `vgpu_gmadr_is_*`, `vgpu_vreg*`, and BAR/config helpers are convenient but make aliasing and offset assumptions implicit. Many subsystems share `intel_vgpu`, so state interactions can be subtle.
- Study notes: use this as the map of ownership: display state under `vgpu->display`, submission state under `vgpu->submission`, memory virtualization under `vgpu->gtt`, and device-global policy/state under `gvt`.
