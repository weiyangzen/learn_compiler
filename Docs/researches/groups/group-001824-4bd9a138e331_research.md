## `sources/bpf-next/drivers/gpu/drm/vkms/vkms_luts.c`
Purpose: defines three built-in 256-entry color LUTs for VKMS color pipelines: `linear_eotf`, `srgb_eotf`, and `srgb_inv_eotf`. The arrays are grayscale `drm_color_lut` tables, apparently generated offline from Skia-style transfer functions via the referenced `lutgen` tool.

Important symbols/configuration: `linear_array`, `srgb_array`, `srgb_inv_array`; each is wrapped in a `const struct vkms_color_lut` with `.lut_length = LUT_SIZE` and `.channel_value2index_ratio = 0xff00ffll`. All three wrapper objects are `EXPORT_SYMBOL`, so other VKMS objects/modules can consume them directly.

Dependencies/integration: depends on DRM’s `struct drm_color_lut` from `<drm/drm_mode.h>` and local `vkms_color_lut` definitions from `vkms_drv.h`. This file is static data only, but it is part of VKMS’s color-management path and likely feeds plane/CRTC color operations initialized elsewhere.

Risks/study notes: the correctness is entirely in the generated constants; there is no runtime validation. `channel_value2index_ratio` is a contract with LUT lookup code not shown here, so changes must stay synchronized with LUT indexing math. Because values are grayscale and identical across RGB, this file models transfer functions, not gamut transforms or per-channel calibration.

## `sources/bpf-next/drivers/gpu/drm/vkms/vkms_luts.h`
Purpose: small public header for VKMS LUT exports.

Important symbols/configuration: `#define LUT_SIZE 256`; `extern` declarations for `linear_eotf`, `srgb_eotf`, and `srgb_inv_eotf`.

Dependencies/integration: consumers include this header to get shared LUT definitions without seeing the backing arrays. It establishes the array length contract used by `vkms_luts.c`.

Risks/study notes: only safe if all users assume 256 entries. Any LUT size change is ABI-like within the driver and requires regenerating the tables and auditing lookup code.

## `sources/bpf-next/drivers/gpu/drm/vkms/vkms_output.c`
Purpose: top-level VKMS display-pipeline assembly from a validated `vkmsdev->config`. It creates planes, CRTCs, optional writeback, encoders, connectors, wires up masks, then resets mode config.

Important symbols/configuration: `vkms_output_init()` is the only function. It uses config iterators like `vkms_config_for_each_plane/crtc/encoder/connector`, resolves primary/cursor planes per CRTC, sets `possible_crtcs` and `possible_clones`, and conditionally calls `vkms_enable_writeback_connector()`.

Dependencies/integration: heavily depends on the VKMS config model (`vkms_config_*` helpers), plane/CRTC/connector init helpers, and DRM managed allocation/init helpers such as `drmm_kzalloc`, `drmm_encoder_init`, `drm_connector_attach_encoder`, `drm_mode_config_reset`. This is the integration point where abstract config objects become concrete DRM objects.

Risks/study notes: writeback init failure only logs and does not abort, unlike most other object init failures; that makes writeback optional by behavior, not just config. `possible_clones` handling explicitly links normal encoders and writeback encoders, so clone-mask correctness matters for userspace exposure. Study this together with `vkms_config_*` helpers and `vkms_enable_writeback_connector()`.

## `sources/bpf-next/drivers/gpu/drm/vkms/vkms_plane.c`
Purpose: implements VKMS universal plane lifecycle, framebuffer mapping, atomic validation, and per-plane cached frame metadata needed by the compositor.

Important symbols/configuration: `vkms_formats[]` enumerates supported DRM formats, including RGB, YUV, planar/semi-planar formats, high-bit-depth RGB, and small `R1/R2/R4/R8`. State hooks are `vkms_plane_duplicate_state`, `vkms_plane_destroy_state`, `vkms_plane_reset`; atomic helpers are `vkms_plane_atomic_check`, `vkms_plane_atomic_update`, `vkms_prepare_fb`, `vkms_cleanup_fb`; constructor is `vkms_plane_init()`.

Dependencies/integration: builds on DRM shadow-plane helpers (`__drm_gem_*shadow_plane_state`, `drm_gem_fb_vmap/vunmap`, `drm_atomic_helper_check_plane_state`) plus VKMS pixel IO/conversion helpers from `vkms_formats.h` such as `get_pixel_read_line_function()` and `get_conversion_matrix_to_argb_u16()`. If `vkms_config_plane_get_default_pipeline()` is true, it enables color operations through `vkms_initialize_colorops()`.

Risks/study notes: reference ownership is subtle. `atomic_update()` grabs an FB ref into `frame_info`, and `destroy_state()` conditionally drops it only if a CRTC exists and a read refcount is present; this is worth auditing against all state transitions. `vkms_plane_reset()` allocates a fresh `vkms_plane_state` but does not allocate `frame_info`; that implies later code must tolerate a null/late-created `frame_info` or `__drm_gem_reset_shadow_plane()` must provide enough baseline state. Format support breadth means conversion paths, color encoding/range properties, and rotation handling are key follow-up study areas.

## `sources/bpf-next/drivers/gpu/drm/vkms/vkms_writeback.c`
Purpose: implements VKMS writeback connector support, including mode exposure, job preparation/cleanup, atomic validation, and handoff into the VKMS composer.

Important symbols/configuration: `vkms_wb_formats[]` is the allowed writeback format set. Core hooks are `vkms_wb_atomic_check`, `vkms_wb_connector_get_modes`, `vkms_wb_prepare_job`, `vkms_wb_cleanup_job`, `vkms_wb_atomic_commit`; public entry point is `vkms_enable_writeback_connector()`.

Dependencies/integration: uses DRM writeback APIs (`drmm_writeback_connector_init`, `drm_writeback_queue_job`, `drm_atomic_helper_check_wb_connector_state`) and VKMS compositor state (`vkms_output`, `vkms_crtc_state`, `vkms_set_composer`, `composer_lock`). Prepared jobs map GEM-backed FBs and store a private `vkms_writeback_job` in `job->priv`.

Risks/study notes: `atomic_commit()` assumes `connector_state->writeback_job` exists and dereferences it without an early null check; safety depends on helper-layer guarantees. Synchronization around `active_writeback` and `wb_pending` is spinlock-protected, so producer/consumer ordering with the composer thread is central. Size validation requires exact CRTC mode match, so no scaling/cropping writeback path exists here.

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/Kconfig`
Purpose: Kconfig entry for enabling the VMware virtual GPU DRM driver and an optional x86-only instrumentation knob.

Important symbols/configuration: `CONFIG_DRM_VMWGFX` is a `tristate`, depends on `DRM && PCI` and `(X86 && HYPERVISOR_GUEST) || ARM64`, selects `DRM_CLIENT_SELECTION`, `DRM_TTM`, `DRM_TTM_HELPER`, `MAPPING_DIRTY_HELPERS`, and temporarily `DRM_KMS_HELPER`. `CONFIG_DRM_VMWGFX_MKSSTATS` enables default `mksGuestStats` instrumentation and depends on `X86`.

Dependencies/integration: the temporary `DRM_KMS_HELPER` select is documented as transitional for legacy `drm_crtc_init` usage. The MKS stats option aligns with types in `vm_basic_types.h`.

Risks/study notes: the architecture gating is policy, not just hardware description; ARM64 is allowed without the `HYPERVISOR_GUEST` predicate. The comment about `DRM_KMS_HELPER` indicates ongoing refactor debt.

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/Makefile`
Purpose: defines the vmwgfx module object composition.

Important symbols/configuration: `vmwgfx-y := ...` lists the full object set linked into `vmwgfx.o`, including execution, TTM/BO, modesetting, command buffer, resource, shader, validation, dirty tracking, and `vmwgfx_vkms.o`. `obj-$(CONFIG_DRM_VMWGFX) := vmwgfx.o` ties it to the Kconfig symbol.

Dependencies/integration: this is the build manifest for the whole driver and shows that the device-include headers in this work item support a large multi-file implementation. Presence of `vmwgfx_vkms.o` suggests an internal virtual KMS path distinct from the standalone `vkms` driver.

Risks/study notes: object ordering can matter for initcall/link-time symbol resolution only in limited cases, but this list is still useful for subsystem mapping. It is a good starting point for locating the code that consumes the SVGA ABI headers.

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/device_include/svga3d_cmd.h`
Purpose: primary packed ABI header for VMware SVGA 3D FIFO commands. It enumerates command IDs and defines the exact binary layouts for pre-DX and guest-backed object commands sent to the virtual device.

Important symbols/configuration: `SVGAFifo3dCmdId` spans legacy, GB object, screen target, logic ops, and DX-related command IDs. `SVGA3dCmdHeader` gives the generic command envelope. The rest of the file is a large catalog of `#pragma pack(push, 1)` structs like `SVGA3dCmdDefineSurface`, `SVGA3dCmdSurfaceDMA`, `SVGA3dCmdDrawPrimitives`, `SVGA3dCmdDefineGBSurface_v4`, `SVGA3dCmdScreenCopy`, and table-entry structs such as `SVGAOTableSurfaceEntry`.

Dependencies/integration: includes `svga3d_types.h`, `svga3d_limits.h`, and `svga_reg.h`; consumers can build FIFO packets directly from these layouts. This header is effectively a device protocol spec shared by guest driver code and virtual hardware expectations.

Risks/study notes: ABI stability is the main concern. The packed structs, fixed-width aliases, and explicit field ordering must not drift. Bitfields like `SVGA3dSurfaceDMAFlags` and command IDs marked `DEAD`/`RESERVED` signal long-lived compatibility baggage. Study alongside `svga3d_types.h` and `svga3d_dx.h` to understand how old and DX-era command spaces coexist.

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/device_include/svga3d_devcaps.h`
Purpose: enumerates SVGA 3D capability indices and hardware-version helpers used to query virtual device feature support.

Important symbols/configuration: `SVGA3D_MAKE_HWVERSION`, `SVGA3D_MAJOR_HWVERSION`, `SVGA3D_MINOR_HWVERSION`; `SVGA3dHardwareVersion`; a long series of `SVGA3D_DEVCAP_*` indices up to `SVGA3D_DEVCAP_MAX`; DX-format capability flags such as `SVGA3D_DXFMT_SUPPORTED`; and `SVGA3dDevCapResult`, a union for bool/int/uint/float cap values.

Dependencies/integration: includes `svga3d_types.h` and provides the symbolic indices likely used with registers/FIFO cap tables defined elsewhere. It is part of device probing and feature gating.

Risks/study notes: these are numeric protocol constants, so renumbering is impossible. Several “DEAD” and “MISSING” markers indicate historical holes that must remain reserved. Capability interpretation is type-sensitive, hence the `SVGA3dDevCapResult` union.

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/device_include/svga3d_dx.h`
Purpose: packed ABI header for DX10/DX11-era SVGA 3D commands, cotable entry formats, and DX context memory layouts.

Important symbols/configuration: defines many small DX enums/limits, then a large set of command structs such as `SVGA3dCmdDXSetShader`, `SVGA3dCmdDXDrawIndexedInstanced`, `SVGA3dCmdDXDefineShaderResourceView`, `SVGA3dCmdDXDefineBlendState`, `SVGA3dCmdDXDefineRasterizerState_v2`, `SVGA3dCmdDXSetUAViews`, and `SVGA3dCmdDXSetCOTable`. It also defines persistent MOB formats like `SVGADXContextMobFormat` and `SVGADXShaderIfaceMobFormat`.

Dependencies/integration: includes `svga_reg.h`, `svga3d_limits.h`, and `svga3d_types.h`. This extends the command/type system from `svga3d_cmd.h` into the DX pipeline and appears central for command-buffer submission and context serialization.

Risks/study notes: very high ABI sensitivity. Packed layout, array sizes, padding fields, and max constants must match host expectations exactly. Many structs intentionally contain trailing variable payloads or opaque padding for fixed-size cotable entries; those are easy places to introduce silent breakage. Follow-up study should map which driver files marshal these commands.

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/device_include/svga3d_limits.h`
Purpose: central limit constants for the SVGA 3D protocol.

Important symbols/configuration: max context/surface counts, max UAVs/render targets, max shader IDs, texture units/lights, shader memory, clip planes, surface array sizes, vertex arrays, sample count, and sandbox/“SBX” data-size ranges.

Dependencies/integration: included by command/type/register headers to size arrays and validate guest-visible resource bounds.

Risks/study notes: this is effectively part of the ABI. Duplicate constants also appear in other headers, so consistency matters. Some values are policy bounds rather than wire-format necessities, so consumers may rely on them for allocation sizing.

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/device_include/svga3d_reg.h`
Purpose: convenience umbrella header for SVGA 3D hardware definitions.

Important symbols/configuration: it only includes `svga_reg.h`, `svga3d_types.h`, `svga3d_limits.h`, `svga3d_cmd.h`, `svga3d_dx.h`, and `svga3d_devcaps.h`.

Dependencies/integration: intended as the single include point for code that needs the full SVGA 3D protocol surface.

Risks/study notes: include-order is curated here; cyclic/header-order issues in the protocol headers would surface through this file first.

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/device_include/svga3d_surfacedefs.h`
Purpose: static surface-format metadata table for SVGA 3D formats. It classifies formats and describes block geometry, bytes-per-block, and per-channel bit widths/offsets.

Important symbols/configuration: `SVGA3dBlockDesc` is a large compositional bitmask taxonomy for color/depth/compression/YUV/typed-ness. `SVGA3dSurfaceDesc` describes one format. `g_SVGA3dSurfaceDescs[]` is the actual lookup table mapping `SVGA3dSurfaceFormat` values to structural metadata.

Dependencies/integration: depends on `svga3d_types.h`; likely used by vmwgfx code for format validation, pitch/block math, conversions, and capability checks. The table mirrors the enum numbering in `SVGA3dSurfaceFormat`.

Risks/study notes: table/index synchronization with `SVGA3dSurfaceFormat` is critical. Any enum insertion requires table maintenance in lockstep. Because many entries encode compressed, typeless, and planar formats, bugs here would propagate into size calculations and DMA bounds.

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/device_include/svga3d_types.h`
Purpose: foundational type and enum layer for the SVGA 3D protocol. It defines resource IDs, geometry structs, format enums, flag masks, render-state enums, shader/query types, OTables/COTables, and many other shared binary types.

Important symbols/configuration: notable high-value pieces are `SVGA3dSurfaceFormat`, `SVGA3dSurfaceAllFlags` and many `SVGA3D_SURFACE_*` masks, geometry structs like `SVGA3dRect/Box/SurfaceImageId`, pipeline enums such as `SVGA3dRenderStateName`, `SVGA3dPrimitiveType`, `SVGA3dShaderType`, query/result structs, and table-type enums `SVGAOTableType` and `SVGACOTableType`.

Dependencies/integration: includes `vm_basic_types.h` for fixed-width aliases and base macros. Nearly every other SVGA header in this subset builds on these definitions.

Risks/study notes: this file mixes pure wire types with policy/validation masks. Numerous disallowed-mask macros are effectively driver-side rules about surface usage combinations. Bitfield unions and 64-bit flag composition deserve care on cross-compiler/cross-arch builds. This is the best first file to study before `svga3d_cmd.h` and `svga3d_dx.h`.

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/device_include/svga_escape.h`
Purpose: vendor-specific SVGA escape command definitions outside the standard FIFO command set.

Important symbols/configuration: namespace IDs `SVGA_ESCAPE_NSID_VMWARE` and `SVGA_ESCAPE_NSID_DEVEL`; fullscreen hint constants; packed `SVGAEscapeHintFullscreen` payload.

Dependencies/integration: likely used with the generic `SVGA_CMD_ESCAPE`/`SVGAFifoCmdEscape` path defined in `svga_reg.h`.

Risks/study notes: escape commands are loosely typed extension points, so namespace and payload-size correctness matter. The file is small but ABI-facing.

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/device_include/svga_overlay.h`
Purpose: definitions for VMware video overlay escape commands and overlay register programming.

Important symbols/configuration: overlay pixel formats (`SVGA_OVERLAY_FORMAT_*`), escape command constants for video register set/flush, and FIFO/escape payload structs like `SVGAEscapeVideoSetRegs`, `SVGAFifoEscapeCmdVideoSetAllRegs`.

Dependencies/integration: includes `svga_reg.h` for `SVGA_VIDEO_NUM_REGS` and shared base types. This header supports video-overlay control paths distinct from the main 3D command stream.

Risks/study notes: structs with trailing `items[1]` are variable-length payload templates, so allocation/marshalling code must size them carefully. Overlay format support is limited and old-style.

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/device_include/svga_reg.h`
Purpose: core virtual hardware register/FIFO definition header for VMware SVGA II. It covers device registers, capabilities, guest memory descriptors, FIFO command IDs, cursor/screen objects, command-buffer headers, overlay regs, and sizing constants.

Important symbols/configuration: register enums `SVGA_REG_*`; capability flags `SVGA_CAP_*` and `SVGA_CAP2_*`; FIFO registers/caps `SVGA_FIFO_*`; command IDs `SVGAFifoCmdId`; packed structs such as `SVGAGuestPtr`, `SVGACBHeader`, `SVGAScreenObject`, `SVGAFifoCmdDefineScreen`, `SVGAFifoCmdDefineGMRFB`, and overlay-related types. Memory defaults like `SVGA_VRAM_SIZE`, `SVGA_FIFO_SIZE`, `SVGA_MEMORY_SIZE_DEFAULT` are also set here.

Dependencies/integration: includes `vm_basic_types.h`. This is the lowest-level ABI surface for the vmwgfx driver and the umbrella upon which 3D and overlay headers build.

Risks/study notes: this file mixes register programming API, FIFO protocol, and sizing defaults in one place. Packed command structs and bitmask capability fields are ABI-critical. Some defaults are build-environment dependent (`VMX86_SERVER`), so behavior can vary across consumer environments.

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/device_include/vm_basic_types.h`
Purpose: VMware-local basic type layer that bridges Linux kernel types/macros into the SVGA ABI headers and also defines MKS guest statistics structures.

Important symbols/configuration: fixed-width aliases (`uint32`, `int32`, `PPN64`, etc.), max-value macros, byte-shift helpers like `MBYTES_2_BYTES`, and the `MKSGuestStat*` family culminating in `MKSGuestStatInstanceDescriptor`.

Dependencies/integration: includes `<linux/kernel.h>`, `<linux/mm.h>`, and `<asm/page.h>`. Every SVGA protocol header here depends on these typedefs. The MKS stats types relate back to `CONFIG_DRM_VMWGFX_MKSSTATS`.

Risks/study notes: this is not a generic portability header; it is Linux-kernel specific despite VMware-style typedef names. The stats descriptor embeds user-level virtual addresses and pinned-page lists, so layout compatibility matters if host-side tools parse it directly.
