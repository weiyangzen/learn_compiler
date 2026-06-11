## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvhw/class/clc57d.h`
Defines the `NVC57D` display/core class register-method ABI as preprocessor field macros. Main symbols cover window format/usage bounds, head procamp/output/pixel clock/raster/CRC/OLUT programming; it depends on `drf.h`-style consumers to pack bitfields, integrates as low-level command definitions for display channel code, and the main risk is silent misuse of indexed registers or enum values because there is no type checking or semantic validation.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvhw/class/clc57e.h`
Describes the `NVC57E` window/overlay-like class methods for image size, storage layout, format selection, planar planes, scaling points, present control, color matrix coefficients, and ILUT setup. It is consumed by pushbuffer/method emitters, likely paired with `NVC57D` head/window control; study the supported pixel/YUV formats and note risks around planar indexing, packed-vs-planar confusion, and width/height field limits.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvhw/class/clc97b.h`
Defines the `NVC97B` DMA pushbuffer opcode encoding rather than a stateful register block. Important symbols are opcode, method count/offset, jump offset, and subdevice-mask fields; it integrates into channel command stream assembly, and the main risk is malformed bit packing producing invalid methods or control-flow in the DMA stream.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvhw/class/clca7d.h`
Large Blackwell-era display core class header for `NVCA7D`, extending earlier display control with update/notifier/interlock routing, SOR control, window ownership/physical mapping, richer head control, cursor/CRC/OLUT/tile programming. It depends on the same DRF-style packing model as other class headers, appears to supersede/extend `NVC57D`, and risks include duplicated-looking enums across generations, many indexed register families, and semantic traps around lock pins, physical windows, overfetch, and address-target encodings.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvhw/class/clca7e.h`
Companion `NVCA7E` image/window class for Blackwell display channels, with notifier control, size/storage, expanded format list, planar pitch, scaling/present control, ILUT, and explicit notifier/ISO/ILUT surface addresses. It integrates with `NVCA7D` for per-window image programming; key study points are new stereo-present fields and address-kind/target bits, with risk from plane/address misconfiguration and missing memory-layout flag compared with older `NVC57E`.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvhw/drf.h`
Core bitfield-manipulation infrastructure for NVIDIA register definition files: extracts low/high bits from `a:b` macros, builds masks, and generates `NVVAL`, `NVDEF`, `DRF_*`, and multiword access helpers. It is the glue that makes the `nvhw/class` and `nvhw/ref` headers usable from C, heavily depended on by `nvif/object.h`; risks are macro complexity, repeated-evaluation surprises, statement-expression GNU extensions, and opaque compile errors when field definitions are malformed.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvhw/ref/gb100/dev_hshub_base.h`
Reference register definitions for GB100 HSHUB address windows, primarily PCIe/system-memory flush addresses in low/high halves plus an engine-group variant. It is pure register metadata for MMIO users, likely combined with `DRF`/`NVIF_*32` helpers; main risk is mixing base-relative region macros with absolute addresses or ignoring the documented address masks.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvhw/ref/gb10b/dev_fbhub.h`
Minimal GB10B FBHUB MMIO definition file exposing PCIe flush system-memory low/high address registers and masks. It integrates into memory-management or flush programming paths; risk is straightforward but high impact if address alignment/mask rules are not respected.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvhw/ref/gb202/dev_ce.h`
Single-register reference for GB202 copy-engine GRCE mask configuration. The useful symbol is `NV_CE_GRCE_MASK_VALUE` with init value `0x00f`; likely consumed by bring-up or engine routing code, with study focus on what the 10-bit mask semantically gates because this file alone does not explain it.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvhw/ref/gb202/dev_therm.h`
GB202 thermal/I2CS scratch register definitions, especially the alias expressing FSP boot-complete status with success/failure constants. It integrates with firmware bring-up/status polling; risk is that the aliasing is semantic only, so callers must know they are reading a shared scratch register rather than a dedicated status register.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvhw/ref/gh100/dev_falcon_v4.h`
Reference definitions for GH100 Falcon mailbox registers and a hardware-config bit indicating RISC-V boot ROM privilege lockdown. This is low-level firmware/microcontroller plumbing used by Falcon/FSP management code; study note is the split between writable mailboxes and read-only HWCFG2 capability state, with risk from assuming mailbox protocol semantics not present here.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvhw/ref/gh100/dev_fb.h`
Very small GH100 framebuffer-hub header defining flush address registers and the shared shift constant `NV_PFB_NISO_FLUSH_SYSMEM_ADDR_SHIFT`. It is likely used anywhere flush addresses are formed from page-aligned values; risk is subtle if callers forget the shift/mask convention and program raw byte addresses incorrectly.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvhw/ref/gh100/dev_fsp_pri.h`
Defines GH100 FSP private register ranges for message-queue heads/tails and queue head/tail addresses, each indexed over eight queues. This integrates with firmware communication infrastructure; study the difference between message counters and queue addresses, and watch for off-by-one/index misuse across the parallel arrayed registers.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvhw/ref/gh100/dev_mmu.h`
Major MMU/PTE/PDE ABI header for GH100, defining generic PTE fields plus version-3 PDE, dual-PDE, and PTE layouts including apertures, PCF/cache/ATS encodings, kinds, peer IDs, address shifts, and structure sizes. It underpins page-table construction and decoding in memory-management code, depends on multiword field helpers for >64-bit objects, and carries high risk because tiny bitfield mistakes change permissions, caching, sparsity, or address selection.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvhw/ref/gh100/dev_riscv_pri.h`
Minimal GH100 RISC-V private register header exposing the CPU control register’s `HALTED` bit and init values. It integrates into firmware bring-up/debug paths that poll core state; risk is low but the file is intentionally narrow and does not describe control actions beyond status observation.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvhw/ref/gh100/dev_therm.h`
GH100 variant of the thermal scratch/FSP boot-complete status header, structurally the same as the GB202 one but with different base address. Integration and risks are the same: firmware status polling via a generic scratch register alias.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvhw/ref/gh100/dev_xtl_ep_pri.h`
Defines only the `NV_EP_PCFGM` register-domain range for GH100 endpoint PCIe config/private space. It is a region identifier rather than a field catalog, so its integration role is address-space selection; study note is that code must pair it with other headers or hardcoded offsets, since this file alone cannot drive register programming.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvhw/ref/gh100/pri_nv_xal_ep.h`
Tiny helper header for GH100 XAL endpoint BAR0 windowing with a base shift, base field, and register offset. It likely supports BAR remapping logic in PCIe endpoint code; the main risk is misunderstanding whether `BASE` is stored shifted or raw, though the explicit `*_SHIFT` constant signals the packing rule.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/chan.h`
Declares the high-level `nvif_chan` object used by user/client-facing channel code, including per-channel function vectors for push, GPFIFO, and semaphore release plus mapped userd/gpfifo/sema state and helpers for ctor/post/wait/kick. It depends on `push.h` and `nvif_map` from `object.h`, integrates as the runtime abstraction over hardware channel classes (`506f`, `906f`, `c36f` variants), and risks center on synchronization, free-space accounting, and variant-specific function pointer correctness.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/cl0002.h`
Defines class payload structs for DMA objects across several GPU generations: generic `nv_dma_v0`, `nv50_dma_v0`, `gf100_dma_v0`, and `gf119_dma_v0`. These structs describe target/access/privilege/partition/compression/kind/page attributes for object creation via NVIF ioctls; study note is the generational drift in fields, and risk comes from choosing the wrong struct/class combination.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/cl0046.h`
Single constant header exposing `NV04_DISP_NTFY_CONN`, presumably a notification/method ID for legacy display connection events. It integrates only through higher-level NV04 display code; risk is low but the file is intentionally context-free.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/cl0080.h`
Defines `NV_DEVICE` query payloads and method IDs: fixed-format `nv_device_info_v0`, extensible `nv_device_info_v1`, device time, and a namespace of `NV_DEVICE_HOST_*` information selectors for runlists, channels, and engine masks. It is central to device discovery in `nvif_device`, and risks include version handling and the mixed use of raw method IDs plus 64-bit selector values.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/cl9097.h`
Defines FERMI-class ZBC method IDs and payload structs for color and depth entries, including format enums and DS/L2 representations. It integrates with 3D engine object creation/method calls for compression-clear state programming; study the split between color and depth formats, and note risk around index reuse and format-specific data interpretation.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/class.h`
Master catalog of NVIF class IDs, mixing internal synthetic negative classes with NVIDIA-assigned hardware/software classes for device, memory, VMM, channels, display blocks, engines, codecs, and compute generations up through Blackwell. It is foundational for object creation and class negotiation across the NVIF stack; the main risk is choosing a class unsupported by a device or pairing it with the wrong interface struct version.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/clb069.h`
Small fault-buffer interface header defining `nvif_clb069_v0` ring metadata and an empty event-args union. It likely fronts Maxwell/Volta fault-buffer objects; study note is that the wire ABI is mostly queue indices/counts here, with missing event payload fields suggesting notification-only semantics.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/client.h`
Declares `nvif_client`, the top-level NVIF object wrapper containing an `nvif_object` and selected driver backend, plus ctor/dtor/suspend/resume entry points. It depends on `nvif/object.h`, integrates as the root parent for all later NVIF objects, and risks are lifecycle/ownership bugs because nearly every object hangs off the client.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/conn.h`
Declares `nvif_conn`, a display connector object with discovered connector type and event construction helpers. It depends on `object.h`, `event.h`, and forward-declared `nvif_disp`; its role is the object-oriented wrapper around `if0011` connector ABI, with low-level risk around handle/id confusion since `nvif_conn_id()` returns `object.handle`.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/device.h`
Defines `nvif_device`, bundling an `nvif_object`, cached `nv_device_info_v0`, runlist metadata array, and `nvif_user` mapping helper, plus ctor/map/time APIs. It depends on `cl0080.h` and `user.h`, integrates as the gateway from client to hardware capabilities, and risks include stale cached info or partial initialization of runlist arrays.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/disp.h`
Minimal display-object wrapper `nvif_disp` with masks for connectors, outputs, and heads plus ctor/dtor declarations. It depends on `object.h` and sits above connector/output/head child objects; study note is that its ABI state is just bitmasks, leaving most display semantics to other headers.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/driver.h`
Backend-driver vtable for NVIF transport: init/suspend/resume/ioctl/map/unmap plus `nvif_driver_init()` and the exported `nvif_driver_nvkm`. It is the abstraction layer beneath `nvif_client/object`, and the main risks are backend contract mismatches, especially around mapping lifetime and the odd `void **hack` ioctl out-parameter.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/event.h`
Provides generic event object support: callback type, `nvif_event` struct, constructed check, ctor/dtor, and allow/block controls. It depends on `object.h` and the wire ABI in `if000e.h`, integrates as the common notification mechanism for connectors, heads, channels, etc., and risks include wait-vs-async semantics and callback lifetime.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/fifo.h`
Contains runlist-selection helpers, especially `nvif_fifo_runlist_ce()` which derives copy-engine-capable runlists while excluding GRCE-only overlap unless necessary. It depends on `device.h` and `NV_DEVICE_HOST_RUNLIST_ENGINES_*` masks; the study point is the specific fallback rule when CE-only runlists do not exist.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/head.h`
Defines `nvif_head`, the display head wrapper with ctor/dtor, ID accessor, and vblank event construction. It depends on `object.h` and `event.h`, mapping the `if0013` ABI into an object; risk is low, mostly around object-handle versus logical head index semantics.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/if0000.h`
Wire-format struct `nvif_client_v0` for creating a client object, essentially just version plus a 32-byte name. It is consumed during root object creation; risk is mostly ABI-version mismatch.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/if0001.h`
Defines control/pstate method IDs and payloads for querying power-state info, iterating attributes, and setting user-requested states. It integrates with control objects rather than hardware MMIO, and the main study points are negative sentinel values for unknown/perfmon/disable states and the iterative `index` protocol.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/if0004.h`
Legacy NV04 software-channel ABI: empty event args union, `NV04_NVSW_GET_REF` method, and its reply struct carrying a reference count/value. Integration appears limited to old software objects; risk is minimal.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/if0005.h`
Single constant `NV10_NVSW_NTFY_UEVENT` for newer software-channel user events. It is a bare ABI token with no payload definition here.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/if0008.h`
MMU query ABI: top-level `nvif_mmu_v0` plus subordinate heap/type/kind method IDs and structs describing heap sizes, memory-type capabilities, and supported kinds. It integrates directly with `nvif_mmu`, and risks include interpreting compact per-type flags incorrectly when selecting allocatable memory classes.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/if000a.h`
Base memory-object ABI: `nvif_mem_v0` for generic memory allocation/opening and `nvif_mem_ram_v0` for RAM-backed scatter-gather/DMA handoff. It is shared by generation-specific memory class headers, and the visible risk is that `data[]` is open-ended and chipset-specific, so callers must know the matching extension layout.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/if000b.h`
NV04 memory ABI extension header, mostly placeholder `vn` structs that document reuse of generic `nvif_mem_vX`/map layouts. Its integration role is type tagging for old-class memory objects; there is little standalone logic to study.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/if000c.h`
Core VMM ABI for creating address spaces and issuing get/put/map/unmap/raw/pfnmap/pfnclr operations, with structs for page capabilities, VA allocation, raw multi-op execution, and explicit PFN mapping flags. It is central to virtual memory management across generations, and risks are high because callers directly control addresses, sparse state, permissions, and physical mappings.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/if000d.h`
NV04 VMM extension header with placeholder versioned structs indicating reuse of base VMM/map layouts. It exists for class-specific typing rather than extra semantics.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/if000e.h`
Generic event wire ABI: versioned event-ctor payload plus allow/block method IDs and empty arg unions. It backs `nvif_event` across all object types; the design is intentionally generic, so payload interpretation is delegated to per-object event headers.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/if0010.h`
Display-object creation ABI carrying connector/output/head masks in `nvif_disp_v0`. It is consumed by `nvif_disp_ctor()` and serves as a discovery snapshot rather than an operational command set.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/if0011.h`
Connector-object ABI defining creation args with connector type plus event subscription args for plug/unplug/IRQ. It integrates with `nvif_conn`, and the main risk is relying on DCB table indices and type enums that are transport values, not generic DRM enums.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/if0012.h`
Large output-object ABI covering discovery, EDID, acquire/release, backlight, LVDS, HDMI infoframes/ELD, and extensive DisplayPort AUX/training/MST operations. It underpins `nvif_outp`, depends on DRM DP constants for receiver-capability sizing, and risks are substantial because many operations are protocol-sensitive and share compact, versioned structs with overloaded unions.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/if0013.h`
Head-object ABI: simple head creation/event args plus `SCANOUTPOS` method reply fields for timing and raster position. It integrates with vblank/timestamp logic; study note is the explicit dual timestamps and blanking boundaries.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/if0014.h`
Display-channel creation ABI exposing `nvif_disp_chan_v0` with channel id and pushbuffer pointer. It is the thin wire layer beneath display DMA/window/core channel wrappers, with low risk beyond matching channel IDs to the right display class.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/if0020.h`
Channel-object ABI for FIFO channels, carrying runlist/runq/privilege/VMM/ctxdma/push/userd metadata, token/chid, and instance memory aperture/address; it also defines channel event types. This is central to GPU execution-context creation, and the main risks are field interdependence and generation-specific expectations behind a compact generic struct.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/if0021.h`
Channel-group ABI with runlist, CGID, VMM, and variable-length name. It integrates with class IDs like `KEPLER_CHANNEL_GROUP_A`; risk is low but callers must pair it with group-capable channel classes.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/if500b.h`
NV50 memory ABI extension adding `bankswz`, `contig`, and map flags `ro/kind/comp` on top of generic memory structs. It is used with NV50 memory classes and highlights that compression/kind become part of mapping semantics for this generation.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/if500d.h`
NV50 VMM extension adding map flags `ro/priv/kind` on top of generic VMM mapping structures. It integrates with NV50 VMM classes; study note is that permissions and memory kind are passed through map args rather than only through memory object creation.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/if900b.h`
GF100 memory ABI extension simplifying NV50 fields to `contig` on alloc and `ro/kind` on map. It shows generational contraction of the memory-map parameter set; risk is using the wrong generation’s extension fields.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/if900d.h`
GF100 VMM extension adding `vol/ro/priv/kind` to map operations. It integrates with Fermi+ VMM classes, and the notable study point is `vol` support appearing at this generation.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/ifb00d.h`
GM200 VMM extension adds `bigpage` at object creation and keeps `vol/ro/priv/kind` mapping flags. It likely supports larger-page management introduced around Maxwell 2; risk is treating `bigpage` as universal when it is class-specific.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/ifc00d.h`
GP100 VMM extension swaps in `fault_replay` at create time and adds extra VMM methods for fault replay/cancel with a small cancel payload. It integrates with Pascal fault-handling features, and risks are operational: wrong fault identifiers or misuse of replay/cancel flows could destabilize recovery.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/ioctl.h`
Defines the NVIF transport ioctl envelope and submessage structs for class enumeration, object creation/deletion, methods, and mapping/unmapping, using `struct_group_tagged` plus static assertions to freeze header layout. It is the core wire protocol between NVIF clients and drivers, and the main risk is ABI breakage or mis-sized flexible-array payloads.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/log.h`
Debugfs-only infrastructure for tracking logging buffers via `nvif_log` nodes and an `nvif_logs` list, with a shutdown walker and global `gsp_logs`. It integrates with teardown paths for debug logging resources; study note is the contract that `shutdown()` must also unlink the entry.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/mem.h`
Declares the runtime `nvif_mem` wrapper with type/page/address/size and constructors for typed allocations and mapped memory. It depends on `mmu.h`, integrates above the `if000a/if500b/if900b` ABIs, and risks are mainly around selecting the right memory type/page for the target object.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/mmu.h`
Runtime MMU object wrapper mirroring queried capability tables: DMA bit width, heap/type/kind counts, default memory class, per-heap sizes, per-type flags, and kind validity/type-selection helpers. It depends on `object.h`, integrates as the allocator-capability cache for `nvif_mem`/`nvif_vmm`, and risks include interpreting bitmask-based type requirements incorrectly or accepting invalid kinds.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/object.h`
Core NVIF object abstraction with parent/client/name/handle/class/private pointer/MMIO map plus ctor/ioctl/method/map APIs and a large set of register read/write/mask and class-selection macros. It depends on `os.h` and `drf.h`, sits beneath nearly every other NVIF wrapper, and is high-risk because it centralizes lifecycle, MMIO access, and heavy macro metaprogramming.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/os.h`
Platform/OS shim header importing Linux kernel types/services and defining endian-correct `ioread/iowrite*_native` helpers plus a 64-bit write helper built from two 32-bit writes. It is foundational for the whole NVIF layer, and the main study point is that portability here means “across kernel/platform variants,” not userspace portability.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/outp.h`
High-level output object wrapper exposing discovery info, acquire state, and helpers for detection, EDID, backlight, LVDS/HDMI/DP operations, MST IDs, and VCPI programming. It depends on `object.h`, `if0012.h`, and DRM DP headers, integrates as the main display-output control surface, and the key risks are protocol sequencing and keeping `or.id/link` acquisition state coherent.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/parent.h`
Defines the lightweight `nvif_parent` interface with debug/error callbacks and trivial ctor/dtor helpers. It exists so any NVIF object tree can route formatted logging through its parent; risk is minimal but null `func` after destruction would make logging unsafe.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/printf.h`
Logging macros built on `nvif_parent`, formatting messages with client name, handle, and object name, plus `NVIF_ERRON` convenience behavior. It depends on `client.h` and `parent.h`, integrates across the object hierarchy for debug/error reporting, and the main risk is macro side effects or use after partially initialized/destructed parent/object fields.
