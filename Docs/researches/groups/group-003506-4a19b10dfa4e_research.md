## `sources/bpf-next/drivers/video/fbdev/vt8623fb.c`
- Purpose: fbdev PCI driver for VIA VT8623/CLE266 integrated graphics, handling mode validation, VGA register programming, palette updates, pan/blank, suspend/resume, and framebuffer registration.
- Important symbols/config: `struct vt8623fb_info` holds MMIO/VGA state and saved VGA context; `vt8623fb_formats[]` defines supported text/4bpp/8bpp/16bpp/32bpp layouts; `vt8623_pll` and `vt8623_timing_regs` drive clock/timing programming; module params `mode_option` and `mtrr`.
- Dependencies: relies heavily on generic SVGA/VGA helpers (`svga_*`, `vga_*`, `save_vga`/`restore_vga`), fbdev core ops, PCI BAR0 framebuffer/BAR1 MMIO mapping, and write-combining via `arch_phys_wc_add()`.
- Integration role: probe enables the device, maps resources, detects VRAM from sequencer regs `0x34/0x39`, chooses an initial mode via `fb_find_mode()`, then exposes the framebuffer through `vt8623fb_ops`.
- Risks: custom 4bpp blitters explicitly assume 8-pixel alignment and may silently mis-handle other cases; mode programming uses many magic register values with little validation; `mmio_base` is mapped but not directly used here; suspend only toggles fb suspend state and restore path replays `set_par()`.
- Study notes: `set_par()` is the core hardware bring-up path; `check_var()` shows memory/timing constraints; open/release save and restore full VGA text/mode/cmap state for coexistence with VGA console behavior.

## `sources/bpf-next/drivers/video/fbdev/wm8505fb.c`
- Purpose: platform fbdev driver for WonderMedia WM8505/WM8650 display hardware using a simple register block plus optional 2D acceleration hooks.
- Important symbols/config: `struct wm8505fb_info` embeds `struct fb_info`; `wm8505fb_init_hw()`, `wm8505fb_set_timing()`, and `wm8505fb_set_par()` program framebuffer address, colorspace, timings, contrast, and line length; sysfs `contrast` attribute is exported via `ATTRIBUTE_GROUPS(wm8505fb)`.
- Dependencies: consumes DT display timing data through `of_get_display_timings()` / `of_get_fb_videomode()`, coherent DMA framebuffer allocation, register offsets from `wm8505fb_regs.h`, and GE ops from `wmt_ge_rops.h`.
- Integration role: `probe()` reads native DT mode and `bits-per-pixel`, allocates a double-height virtual framebuffer (`yres_virtual = yres * 2`), initializes hardware, and registers the fbdev instance.
- Risks: `set_par()` only handles 16 and 32 bpp explicitly; probe computes `fb_mem_len` as `mode.xres * mode.yres * 2 * (bpp / 8)` and assumes exactly two frame buffers; blanking is implemented by zeroing `V_SYNC`, which is hardware-specific and not symmetric with full state restore.
- Study notes: this driver is tightly DT-driven; panning support is hardware backed via `WMT_GOVR_XPAN/YPAN`; acceleration is optional at build/runtime via GE helper availability.

## `sources/bpf-next/drivers/video/fbdev/wm8505fb_regs.h`
- Purpose: register map header for the WM8505 GOVR display block.
- Important symbols/config: offsets for framebuffer base (`WMT_GOVR_FBADDR`), panning (`XPAN/YPAN`), timing generator and timing fields, colorspace, contrast, DVO setup, and register-update control.
- Dependencies: included by `wm8505fb.c`; values are used directly in `writel()` calls.
- Integration role: centralizes hardware ABI offsets so driver code can remain readable.
- Risks: comments note incomplete hardware understanding and reserved/SoC-specific bits; incorrect offsets or bit assumptions would directly corrupt display programming.
- Study notes: `WMT_GOVR_COLORSPACE`/`COLORSPACE1` and timing registers are the most active fields in the visible driver.

## `sources/bpf-next/drivers/video/fbdev/wmt_ge_rops.c`
- Purpose: standalone WonderMedia Graphics Engine raster-op driver exporting accelerated `fillrect`, `copyarea`, and `sync` helpers to fbdev clients.
- Important symbols/config: global `regbase`; register offsets for command/depth/source/dest/status; `pixel_to_pat()` expands logical pixels to hardware pattern words; exported APIs `wmt_ge_fillrect()`, `wmt_ge_copyarea()`, `wmt_ge_sync()`.
- Dependencies: fbdev operation callbacks, platform resource mapping, and a matching DT node `compatible = "wm,prizm-ge-rops"`.
- Integration role: other fb drivers can wire these helpers into `fb_ops`; probe enables the single GE block and stores the MMIO base globally.
- Risks: only one engine instance is supported (`regbase` singleton); ops trust `regbase` exists and the fb format matches limited depth cases; `sync()` busy-waits up to 5,000,000 loops and returns `-EBUSY` on timeout.
- Study notes: depth encoding differs between `fillrect` and `copyarea`; `ROP_XOR` maps to `0x5a`, normal copy/fill to `0xf0`/`0xcc`.

## `sources/bpf-next/drivers/video/fbdev/wmt_ge_rops.h`
- Purpose: public interface for GE raster ops with compile-time fallbacks.
- Important symbols/config: when `CONFIG_FB_WMT_GE_ROPS` is enabled, declares external accelerated helpers; otherwise provides inline fallbacks to `sys_fillrect`, `sys_copyarea`, and no-op `wmt_ge_sync()`.
- Dependencies: fbdev core types and software helpers.
- Integration role: lets client drivers unconditionally reference `wmt_ge_*` without scattering `#ifdef`s.
- Risks: fallback behavior silently changes performance characteristics but preserves semantics.
- Study notes: this header defines the contract between `wm8505fb.c` and `wmt_ge_rops.c`.

## `sources/bpf-next/drivers/video/fbdev/xen-fbfront.c`
- Purpose: Xen PV framebuffer frontend driver using XenBus and a shared page/ring protocol to expose a guest-side framebuffer.
- Important symbols/config: `struct xenfb_info` tracks guest framebuffer memory, dirty rectangle, resize state, shared page, GFN arrays, IRQ, and XenBus device; module param array `video[] = {mem_mb, width, height}`.
- Dependencies: XenBus state machine, event channels/IRQs, `xen/interface/io/fbif.h` ring layout, deferred fb I/O (`fb_deferred_io`), and VM memory-to-GFN conversion.
- Integration role: allocates a vmalloc framebuffer, exports its page list through a shared page, connects to the backend via XenStore keys (`page-ref`, `event-channel`, `protocol`, `feature-update`), and pushes dirty rectangles/resizes as ring events.
- Risks: no grant-table support yet; resize is bounded by initial width/height and buffer size; update transmission can stall behind a full ring and relies on dirty-rectangle coalescing; event handler ignores inbound semantics except advancing producer/consumer.
- Study notes: `xenfb_refresh()` is the main update coalescer; `xenfb_set_par()` only queues a resize event, while actual memory layout stays fixed; deferred I/O is the mechanism that turns page writes into display updates.

## `sources/bpf-next/drivers/video/fbdev/xilinxfb.c`
- Purpose: framebuffer driver for Xilinx TFT/LCD controller cores, supporting either direct bus-mapped registers or PPC DCR access.
- Important symbols/config: platform data `struct xilinxfb_platform_data` controls resolution, virtual resolution, optional preallocated fb physical address, and rotation; `BUS_ACCESS_FLAG`/`LITTLE_ENDIAN_ACCESS` select register access mode; fixed mode assumptions are 32-bit pixels with 640x480-style defaults.
- Dependencies: OF properties (`phys-size`, `resolution`, `virtual-resolution`, `rotate-display`, `xlnx,dcr-splb-slave-if`), optional `CONFIG_PPC_DCR`, DMA coherent allocation or direct `ioremap()` of supplied memory, fbdev core ops.
- Integration role: `xilinxfb_assign()` maps registers, allocates/maps framebuffer memory, detects endianness by readback of `REG_FB_ADDR`, enables the controller, fills `fb_info`, and registers the device.
- Risks: only simple truecolor mode is implemented; no mode switching/check_var path exists; endianness detection is heuristic; using caller-supplied `fb_phys` skips DMA allocation and assumes the memory is already suitable.
- Study notes: register interface is intentionally tiny: framebuffer base and control; virtual width can exceed visible width and drives `line_length`.

## `sources/bpf-next/drivers/video/hdmi.c`
- Purpose: generic HDMI infoframe library implementing init/check/pack/unpack/log helpers for AVI, SPD, Audio, Vendor, and DRM infoframes, plus DP-specific Audio packing.
- Important symbols/config: common checksum helpers; per-type `*_init`, `*_check`, `*_pack_only`, `*_pack`; dispatchers `hdmi_infoframe_pack[_only]()` and `hdmi_infoframe_unpack()`; many enum-to-string log helpers.
- Dependencies: public HDMI/DP UAPI-like structs from `<linux/hdmi.h>` and `<drm/display/drm_dp.h>`, device logging, exported symbols for reuse by display drivers.
- Integration role: central serialization/deserialization layer between structured kernel HDMI metadata and hardware/controller packet buffers.
- Risks: validation is intentionally minimal for some types (for example DRM pack-only does not re-check header fields on its own); unpackers are strict about exact versions/lengths/checksums; vendor handling only accepts HDMI IEEE OUI, rejecting other vendor infoframes.
- Study notes: `*_pack_only()` assumes caller already validated or initialized `length`; `hdmi_audio_infoframe_pack_for_dp()` reuses HDMI payload rules but emits a DP SDP header; logging helpers are useful for debugging parsed metadata.

## `sources/bpf-next/drivers/video/logo/Kconfig`
- Purpose: Kconfig menu for boot logo support and user-selectable source image files.
- Important symbols/config: top-level `LOGO`; booleans `LOGO_LINUX_MONO`, `LOGO_LINUX_VGA16`, `LOGO_LINUX_CLUT224`; file path strings `*_FILE`; hidden `FB_LOGO_EXTRA` defaulting on `SPU_BASE`.
- Dependencies: `FB_CORE || SGI_NEWPORT_CONSOLE`; some defaults vary by architecture (`SUPERH`, `PARISC`, `SPARC`, `SGI`, etc.).
- Integration role: selects which generated logo objects are built and which source PNM files feed generation.
- Risks: file path configs are build-time inputs; invalid or incompatible images will fail later in host tool generation.
- Study notes: help text documents exact expected image format and example ImageMagick commands for producing compliant assets.

## `sources/bpf-next/drivers/video/logo/Makefile`
- Purpose: build rules for Linux logo objects and the `pnmtologo` host tool.
- Important symbols/config: `obj-$(CONFIG_LOGO...)` entries, `hostprogs := pnmtologo`, `quiet_cmd_logo` / `cmd_logo`, explicit rules generating `logo_linux_{mono,vga16,clut224}.c`.
- Dependencies: Kconfig-selected `*_FILE` paths, kernel host build framework, and source `.ppm/.pbm` assets.
- Integration role: converts configured logo images into generated C translation units before normal compilation.
- Risks: build depends on source image correctness and host tool behavior; wildcard target generation (`*_clut224.c`) may produce more generated files than the main three.
- Study notes: generated files are added to `targets`; the conversion type is passed as `mono`, `vga16`, or `clut224`.

## `sources/bpf-next/drivers/video/logo/logo.c`
- Purpose: runtime selector for boot logos embedded in the kernel image.
- Important symbols/config: module param `nologo`; `logos_freed` flipped by `late_initcall_sync(fb_logo_late_init)`; exported `fb_find_logo(int depth)`.
- Dependencies: generated logo symbols such as `logo_linux_mono`, `logo_linux_vga16`, `logo_linux_clut224`, gated by config macros.
- Integration role: callers ask for a logo appropriate to framebuffer depth; function returns the best available compiled-in logo until init data is considered freed.
- Risks: logos are `__initdata`; code explicitly avoids use after late init by checking `logos_freed`; no runtime locking, but state is simple.
- Study notes: selection is depth-threshold based and later configs override earlier ones, so 8bpp prefers `clut224` if enabled.

## `sources/bpf-next/drivers/video/logo/pnmtologo.c`
- Purpose: host-side converter from ASCII PNM images to kernel `struct linux_logo` C source.
- Important symbols/config: supported logo types `mono`, `vga16`, `clut224`, `gray256`; VGA16 palette table `clut_vga16`; parsing helpers `get_number()`, `read_image()`; output paths `write_logo_*()`.
- Dependencies: standard C library only; invoked by the kernel build as `hostprogs`.
- Integration role: enforces image constraints at build time and emits generated `*_data` arrays and optional CLUT arrays with `__initconst`.
- Risks: only ASCII PNM (`P1/P2/P3`) is supported; binary PNM is rejected; `get_number()` contains PBM-specific tolerance for missing whitespace; errors terminate the process via `die()`.
- Study notes: `write_logo_clut224()` dynamically builds the palette capped at 224 colors and stores pixel indices offset by 32; `write_logo_vga16()` packs two 4-bit pixels per byte.

## `sources/bpf-next/drivers/video/nomodeset.c`
- Purpose: global boot-parameter switch disabling kernel modesetting beyond firmware/system framebuffers.
- Important symbols/config: static `video_nomodeset`; exported `video_firmware_drivers_only()`; boot param handler `disable_modeset()` registered with `__setup("nomodeset", ...)`.
- Dependencies: callers include `<video/nomodeset.h>` and consult the exported boolean accessor.
- Integration role: central policy bit that display drivers can check before enabling native modesetting.
- Risks: global one-way setting with no per-device nuance; message indicates only firmware fb remains available.
- Study notes: this file is purely policy plumbing, not a driver.

## `sources/bpf-next/drivers/video/of_display_timing.c`
- Purpose: OF parser converting `display-timings` DT nodes into `struct display_timing` / `struct display_timings`.
- Important symbols/config: `parse_timing_property()` accepts either single-value or min/typ/max triples; `of_parse_display_timing()` fills timing entries plus polarity/interlace flags; exported `of_get_display_timing()` and `of_get_display_timings()`.
- Dependencies: OF property APIs, `display_timing` structures, and `display_timings_release()` from elsewhere.
- Integration role: shared DT parsing utility used by display/fb drivers that want panel or controller timings from device tree.
- Risks: parsing is strict and fails the whole timing on malformed properties; `ret |= ...` aggregates errors coarsely; native mode defaults to first child if `native-mode` phandle is absent.
- Study notes: sync clock polarity is inferred from pixel clock polarity if `syncclk-active` is missing; `of_get_display_timings()` allocates per-child `display_timing` objects and records the native index.

## `sources/bpf-next/drivers/video/of_videomode.c`
- Purpose: thin helper converting DT `display-timings` into a single `struct videomode`.
- Important symbols/config: exported `of_get_videomode(np, vm, index)`; supports `OF_USE_NATIVE_MODE`.
- Dependencies: `of_get_display_timings()`, `videomode_from_timings()`, and `display_timings_release()`.
- Integration role: convenience API for drivers that only need one resolved mode rather than the full timing set.
- Risks: reparses and allocates the full timings list on each call; errors collapse to `-EINVAL` when no timings are found.
- Study notes: actual conversion logic lives in `videomode.c`; this file is mostly DT plumbing.

## `sources/bpf-next/drivers/video/screen_info_generic.c`
- Purpose: generic helpers deriving I/O/memory resources and pixel-format metadata from firmware `struct screen_info`.
- Important symbols/config: `screen_info_resources()` maps video types to resource arrays; `__screen_info_lfb_bits_per_pixel()` reconciles ambiguous firmware depth/BPP reporting; `screen_info_pixel_format()` exports a `struct pixel_format`.
- Dependencies: `screen_info_video_type()`, `__screen_info_lfb_base/size`, and pixel-format helpers/macros from included headers.
- Integration role: lets generic sysfb / firmware-fb users discover resource ownership and format without arch-specific duplication.
- Risks: only a subset of `VIDEO_TYPE_*` values is supported; unsupported types return `-EINVAL`; VGA/EGA resource layout depends on `orig_video_mode` heuristics.
- Study notes: direct-color BPP computation intentionally takes the max of channel endpoints and reported depth to paper over EFI/VBE inconsistencies.

## `sources/bpf-next/drivers/video/screen_info_pci.c`
- Purpose: ties firmware framebuffer `screen_info` to a backing PCI display device and tracks framebuffer BAR relocation.
- Important symbols/config: global relocation state (`screen_info_lfb_pdev`, BAR index, original resource start, offset); `screen_info_apply_fixups()` rewrites `screen_info` base if the PCI resource moved; exported `screen_info_pci_dev()`.
- Dependencies: `sysfb_primary_display.screen`, PCI fixup infrastructure, resource translation with `pcibios_bus_to_resource()`, and `screen_info_resources()`.
- Integration role: early PCI header fixup records the device/resource containing the firmware framebuffer so later sysfb users can associate or relocate it correctly.
- Risks: relocation is only applied when size/offset validation passes; invalid relocations merely disable usefulness by warning; logic only applies to linear framebuffer-capable types.
- Study notes: `DECLARE_PCI_FIXUP_CLASS_HEADER()` makes detection happen during PCI enumeration, before ordinary consumers ask for the device.

## `sources/bpf-next/drivers/video/sticore.c`
- Purpose: core HP STI firmware interface for parisc/PCI graphics, covering ROM discovery, font selection, firmware call marshalling, and primitive text/scroll/clear operations.
- Important symbols/config: global ROM registry `sti_roms[]` / `default_sti`; low-level helpers `store_sti_val()`, `sti_call()`; init/query/render primitives `sti_init_graph()`, `sti_inq_conf()`, `sti_putc()`, `sti_clear()`, `sti_bmove()`; boot params `sti=` and `sti_font=`.
- Dependencies: parisc/PDC/STI firmware interfaces, optional PCI and fb font support, ROM parsing structs from `<video/sticore.h>`, cache flush and low-memory allocation constraints.
- Integration role: discovers STI ROMs from parisc buses or PCI option ROMs, builds `sti_struct`, initializes firmware, chooses fonts, and exports `sti_get_rom()` plus rendering helpers to console code.
- Risks: many paths depend on firmware ABI quirks, 32-vs-64-bit call mode, byte-vs-word mode ROM layouts, and low-address memory; unsupported ROM revisions are explicitly rejected; several loops retry while firmware returns `1`.
- Study notes: ROM parsing and `sti_init_glob_cfg()` are the hardest pieces; font handling can replace ROM fonts with kernel fb fonts; PCI ROM is disabled after copying because ROM and card RAM may overlap.

## `sources/bpf-next/drivers/video/vgastate.c`
- Purpose: reusable VGA mode/font/text/cmap save-and-restore library.
- Important symbols/config: internal `struct regstate`; public `save_vga()` and `restore_vga()`; helpers for text planes, palette, and mode registers; uses `struct vgastate` flags such as `VGA_SAVE_MODE`, `VGA_SAVE_FONTS`, `VGA_SAVE_CMAP`.
- Dependencies: VGA register access helpers, fb/ioremap APIs, vmalloc for saved planes/cmap/register blocks.
- Integration role: lets VGA-based fb drivers preserve existing console/text mode state on open and restore it on release or handoff.
- Risks: behavior is register-layout sensitive; font/text save paths assume classic VGA plane organization and memory windows; allocation failures leave no partial recovery beyond cleanup.
- Study notes: text save/restore temporarily reprograms sequencer/graphics regs to access different planes; `restore_vga()` restores mode before fonts/cmap.

## `sources/bpf-next/drivers/video/videomode.c`
- Purpose: generic conversion helpers from `display_timing` data to resolved `videomode`.
- Important symbols/config: `videomode_from_timing()` copies `.typ` values; `videomode_from_timings()` indexes into a `display_timings` container and converts one entry.
- Dependencies: `display_timings_get()` and timing/videomode structs.
- Integration role: shared leaf utility used by OF helpers and display drivers.
- Risks: only the typical values are used; min/max timing ranges are discarded in the resulting `videomode`.
- Study notes: this file is deliberately minimal and pure data translation.

## `sources/bpf-next/drivers/virt/Kconfig`
- Purpose: top-level Kconfig menu for virtualization support drivers.
- Important symbols/config: `VIRT_DRIVERS`; options `VMGENID`, `FSL_HV_MANAGER`; nested `source` includes for `vboxguest`, `nitro_enclaves`, `acrn`, and unconditional `coco`.
- Dependencies: some options select or depend on subsystem configs like `FSL_SOC`, `EPAPR_PARAVIRT`.
- Integration role: exposes virtualization driver families under one menu and controls whether subordinate driver menus appear.
- Risks: `coco` is sourced outside the `if VIRT_DRIVERS` block, so confidential-computing options are intentionally not gated by the menu.
- Study notes: `VMGENID` help strongly prefers built-in over module for early RNG reseeding.

## `sources/bpf-next/drivers/virt/Makefile`
- Purpose: build orchestration for virtualization drivers.
- Important symbols/config: object selection for `fsl_hypervisor.o`, `vmgenid.o`, always-built subdirs `vboxguest/` and `coco/`, and conditional `nitro_enclaves/` / `acrn/`.
- Dependencies: Kconfig symbols from the virtualization menu and subtrees.
- Integration role: ties enabled virtualization features into the kernel build.
- Risks: `obj-y += vboxguest/` and `obj-y += coco/` mean the subdirs are always descended into, with fine-grained selection happening inside them.
- Study notes: `CONFIG_ACRN_HSM` maps to the `acrn/` subtree, not a single object here.

## `sources/bpf-next/drivers/virt/acrn/Kconfig`
- Purpose: Kconfig entry for the ACRN Hypervisor Service Module.
- Important symbols/config: `ACRN_HSM` tristate, depends on `ACRN_GUEST`, selects `EVENTFD`.
- Dependencies: intended only for ACRN privileged Service VMs.
- Integration role: build-time gate for the userspace-facing HSM misc device and its hypervisor management logic.
- Risks: help text makes clear it should not be used for ordinary ACRN guest operation.
- Study notes: module name is `acrn`.

## `sources/bpf-next/drivers/virt/acrn/Makefile`
- Purpose: build composition for the ACRN HSM module.
- Important symbols/config: `obj-$(CONFIG_ACRN_HSM) := acrn.o`; `acrn-y := hsm.o vm.o mm.o ioreq.o ioeventfd.o irqfd.o`.
- Dependencies: subordinate implementation files, only one of which is visible here.
- Integration role: links the HSM pieces into a single module/object.
- Risks: visible file subset is incomplete, so several declared interfaces in the header are implemented elsewhere.
- Study notes: `hsm.o` is the userspace/miscdevice entrypoint; `ioeventfd.o` handles one auxiliary feature.

## `sources/bpf-next/drivers/virt/acrn/acrn_drv.h`
- Purpose: shared internal header for the ACRN Hypervisor Service Module.
- Important symbols/config: core structs `acrn_vm`, `acrn_ioreq_client`, `vm_memory_region_op`, `vm_memory_region_batch`, `vm_memory_mapping`, `acrn_ioreq_buffer`, `acrn_ioreq_range`; limits like `ACRN_MEM_MAPPING_MAX`, `ACRN_INVALID_VMID`; prototypes for VM, MM, ioreq, ioeventfd, and irqfd subsystems.
- Dependencies: public `<linux/acrn.h>`, miscdevice infrastructure, and hypercall wrappers from `hypercall.h`.
- Integration role: defines in-kernel ABI between HSM source files and documents the ownership/locking model for VM state and I/O request clients.
- Risks: many fields are concurrency-sensitive (`rwlock_t`, `mutex`, `spinlock_t`, waitqueues, workqueues); misuse can break VM lifecycle or I/O dispatch; fixed-size `regions_mapping[256]` bounds mapping cache capacity.
- Study notes: comments are strong and worth reading; they explain the hypervisor-facing data structures and how HSM caches GPA-to-kernel mappings.

## `sources/bpf-next/drivers/virt/acrn/hsm.c`
- Purpose: main miscdevice frontend for ACRN HSM, mapping ioctls and sysfs operations to hypercalls and internal VM helpers.
- Important symbols/config: file ops `acrn_dev_open`, `acrn_dev_ioctl`, `acrn_dev_release`; sysfs `remove_cpu`; miscdevice `acrn_dev` named `acrn_hsm`; module init checks `x86_hyper_type == X86_HYPER_ACRN` and `ACRN_FEATURE_PRIVILEGED_VM`.
- Dependencies: internal helpers from other ACRN files, direct hypercall wrappers from `hypercall.h`, `copy_{from,to}_user`, `memdup_user`, page pinning, CPU hotplug, and CPUID feature detection.
- Integration role: each open file owns one `struct acrn_vm`; ioctls create/destroy/start/pause/reset VMs, map memory, assign devices, configure ioreq/eventfd/irqfd, inject interrupts, and query power-management state.
- Risks: ioctl surface is large and stateful; many commands trust hypervisor-side validation after only basic reserved-field checks; resource cleanup depends on `acrn_vm_destroy()` and per-feature deinit paths; `remove_cpu_store()` temporarily offlines CPUs before hypercall success is known.
- Study notes: invalid VM state is rejected for all ioctls except `CREATE_VM`; PM ioctl handling is split into `pmcmd_ioctl()` with different buffer types per subcommand.

## `sources/bpf-next/drivers/virt/acrn/hypercall.h`
- Purpose: internal header defining ACRN hypercall IDs and small inline wrappers.
- Important symbols/config: ID construction via `_HC_ID()`, command groups `HC_*`, wrappers such as `hcall_create_vm()`, `hcall_set_memory_regions()`, `hcall_notify_req_finish()`, and `hcall_get_cpu_state()`.
- Dependencies: `<asm/acrn.h>` for low-level `acrn_hypercall{1,2}` primitives.
- Integration role: isolates raw hypercall numbers from the rest of HSM code and gives type-specific helper names.
- Risks: wrappers do no validation and assume caller passes Service VM physical addresses where required.
- Study notes: hypercalls generally use either one or two arguments; many operations pass guest-physical addresses of kernel buffers allocated or pinned by HSM.

## `sources/bpf-next/drivers/virt/acrn/ioeventfd.c`
- Purpose: eventfd-backed notification layer for expected guest I/O requests in ACRN HSM.
- Important symbols/config: internal `struct hsm_ioeventfd`; helpers `acrn_ioeventfd_assign()`, `acrn_ioeventfd_deassign()`, `hsm_ioeventfd_match()`, and request handler `acrn_ioeventfd_handler()`.
- Dependencies: Linux `eventfd`, ACRN ioreq client/range APIs, and VM state from `acrn_vm`.
- Integration role: attaches eventfds to MMIO/PIO ranges, registers those ranges with an ACRN ioreq client, and signals the eventfd when matching guest write requests arrive.
- Risks: conflict detection is exact-match based on eventfd/address/type plus optional data matching; read accesses are silently completed with zero; matching allows registered range length to be larger than the request size; cleanup requires holding `ioeventfds_lock`.
- Study notes: `ACRN_IOEVENTFD_FLAG_DATAMATCH` is interpreted inversely to typical wildcard logic here: when the flag is absent, any data matches; initialization creates a dedicated non-default ioreq client named `ioeventfd-<vmid>`.
