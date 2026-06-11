## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/push.h`
Core NVIF pushbuffer builder interface. `struct nvif_push` carries writable buffer pointers plus `wait`/`kick` callbacks and HW tracking; `PUSH_WAIT()` reserves space, `PUSH_KICK()` flushes pending words, and the many `PUSH_*` macros encode method/data sequences with compile-time address-stride assertions. Dependencies are `nvif_mem`, debug printing, and `nvhw/drf.h`; this is the base abstraction consumed by class-specific `push*.h` headers. Main risks are macro density, side-effect sensitivity in arguments, and silent ABI breakage if method spacing or reservation accounting is wrong.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/push006c.h`
Class-specific helpers for NV06C-style DMA method packets. It defines default subchannel assignments (`PUSH006C_SUBC_*`), `PUSH_HDR()` for method/noninc headers using `NV06C_*` bitfields, and `PUSH_JUMP()` for control flow. It layers directly on `push.h` plus `cl006c.h`; integration role is packet-format specialization for engines using the NV06C command stream. Risk is that subchannel defaults are hardcoded and must match caller expectations.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/push206e.h`
Thin extension over `push006c.h` for class `NV206E`. It adds `PUSH_CALL()` encoding a CALL opcode via `NV206E` DMA fields, so callers can emit nested pushbuffer control flow. Dependency surface is minimal (`cl206e.h`); correctness hinges on offset masking and matching hardware packet semantics.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/push507c.h`
Packet helpers for NV507C DMA method streams. `PUSH_HDR()` emits method headers with `METHOD_COUNT`/`METHOD_OFFSET`; `PUSH_JUMP()` emits JUMP packets; `PUSH_MTHD_HDR` and `PUSH_MTHD_INC` connect this format back to generic `push.h` macros. Integration role is another packet ABI specialization; main study point is how each class header maps generic `PUSH_*` machinery onto different field layouts.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/push906f.h`
Packet-format wrapper for NV906F DMA streams with subchannels and multiple secondary ops. It defines `PUSH_HDR()` plus `PUSH_MTHD_HDR`, `PUSH_NINC_HDR`, `PUSH_IMMD_HDR`, and `PUSH_1INC_HDR`, exposing incrementing, non-incrementing, immediate, and one-increment encodings. Depends on `push.h` and `cl906f.h`; integration role is enabling the generic macro layer to target newer DMA command formats. Risk is higher because wrong `SEC_OP` or count values change packet meaning entirely.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/pushc37b.h`
Minimal method-header adapter for `NVC37B` DMA packets. Only `PUSH_HDR()`, `PUSH_MTHD_HDR()`, and `PUSH_MTHD_INC` are defined, so this format appears to support straightforward incrementing method writes only in this header view. Dependency is `clc37b.h`; real behavior is intentionally thin and implementation-free here.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/pushc97b.h`
Same pattern as `pushc37b.h`, but for `NVC97B`. It exposes method packet encoding through `PUSH_HDR()` and generic `PUSH_MTHD_*` hooks, integrating the class with the common pushbuilder layer. Risk is mostly maintenance duplication across very similar packet wrappers.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/timer.h`
User-facing timer wait helper built around GPU/PTIMER time. `struct nvif_timer_wait`, `nvif_timer_wait_init()`, `nvif_timer_wait_test()`, and the `nvif_nsec/usec/msec` macros provide polling-with-timeout loops that return elapsed nanoseconds on success or `-ETIMEDOUT`. Dependency is `nvif/os.h`; integration role is a lightweight timing primitive for NVIF clients. Study note: unlike the NVKM variant, this macro has no timeout warning path.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/unpack.h`
Two compact ABI-unpacking macros for versioned ioctl/object payloads. `nvif_unvers()` treats `-ENOSYS` plus exact-size payload as a supported empty version, while `nvif_unpack()` advances a data pointer past a versioned header and validates remaining payload with caller-supplied predicate `x`. Integration role is defensive parsing of variable-version binary interfaces; risk is macro assignment-in-condition style and dependence on caller-managed pointer/size lifetimes.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/user.h`
Declares the NVIF “user” object wrapper. `struct nvif_user` embeds `nvif_object` and dispatches through `nvif_user_func` (`doorbell`, `time`); constructor/destructor APIs act on `nvif_device`, and `nvif_userc361` is an exported backend. Integration role is a tiny abstraction for per-device user services; implementation details are intentionally elsewhere.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/vmm.h`
NVIF-side virtual memory manager API. `struct nvif_vmm` describes supported page kinds and managed address range; `nvif_vma` is a simple allocated span; calls cover constructor/destructor, allocation (`get/put`), mapping, and raw operations. It depends on `nvif_object` and opaque MMU/memory types, acting as the user/client-side counterpart to NVKM MMU/VMM code. Risk areas are page-type selection, sparse/raw semantics, and lifetime pairing of get/map/put.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/core/client.h`
Kernel-internal client object definition. `struct nvkm_client` owns an object tree (`objroot`), client-visible debug level, UMEM list, and an event callback; `nvkm_client_new()` constructs it. Logging macros (`nvif_*`) tag messages with client name, handle, and class, so this header also defines a client-facing diagnostics contract. Concurrency around `obj_lock` and `lock` matters because object lookup and memory tracking are shared state.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/core/debug.h`
Simple debug-level enum-like constants from `NV_DBG_FATAL` through `NV_DBG_SPAM`. This file is dependency glue for all logging macros in NVKM/NVIF headers; changing values would alter logging thresholds globally. Study note: many later macros compare `debug >= NV_DBG_*`, so ordering is semantically significant.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/core/device.h`
Central device object and device-level helpers. `struct nvkm_device` aggregates hardware identity, subdevice/engine layout generated from `layout.h`, BAR/I/O access base, interrupt lists, and function tables for platform-specific lifecycle/resource access. It depends on `oclass`, suspend, interrupts, and many generated layout entries; integration role is the top-level container every subdevice/engine hangs off. Risks are large shared mutable state, macro-generated structure shape, and direct register accessor misuse via `nvkm_rd/wr/mask`.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/core/engine.h`
Generic engine base class. `struct nvkm_engine` extends `nvkm_subdev` with engine callbacks (`nvkm_engine_func`) covering lifecycle, reset, nonstall IRQ, tiling, channel-switch state, class enumeration, and FIFO-specific class creation. It integrates every engine implementation under a common constructor/refcount/reset interface. Study note: the split between `base`, `fifo`, `cclass`, and `sclass[]` is the main class-dispatch surface.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/core/enum.h`
Utility declarations for mapping values and bitfields to names. `nvkm_enum_find()` scans `struct nvkm_enum`; `nvkm_snprintbf()` pretty-prints masks from `struct nvkm_bitfield`. Integration role is diagnostics and table-driven decoding, not policy. Risk is low; usefulness depends on consistent external tables.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/core/event.h`
Shared event/notification framework. `struct nvkm_event` tracks type/index reference counts plus notification lists; `nvkm_event_ntfy` represents a callback registration with allow/block state; exported APIs manage init/fini, add/del, validate, and user-event bridges (`nvkm_uevent_*`). It depends on `nvkm_subdev`, locking primitives, and object/oclass forward decls; integration role is core async signaling across subdevices. Risks are lock ordering and refcount/list synchronization, explicitly called out by the per-instance lockdep-class comment.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/core/falcon.h`
High-level Falcon microcontroller support and firmware boot plumbing. It defines Falcon memory types, PIO/DMA transfer function tables, generic load/reset helpers, logging macros, `nvkm_falcon_fw` firmware state, queue-manager/message abstractions, and many chipset-specific helpers/exported implementations. Dependencies include `core/firmware.h` and engine-side Falcon definitions; integration role is the shared control plane for PMU/SEC2/NVDEC/NVENC/GSP/FSP-class engines. Risks are substantial: firmware layout fields are ABI-like, load/boot ordering is delicate, and queue/message structs underpin cross-CPU protocol correctness.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/core/firmware.h`
Firmware image wrapper and firmware-selection macro. `struct nvkm_firmware` abstracts firmware storage type (RAM/DMA/SGT), host image bytes, physical address, and backing `nvkm_memory`; helper APIs load blobs/named firmware. `nvkm_firmware_load()` is the most important symbol: it interprets device options like `Nv<name>Fw` and `Nv<name>FwVer`, picks a loader entry, and returns either the chosen interface or `ERR_PTR`. Integration role is common firmware policy; risk is that option parsing affects runtime firmware path/version selection globally.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/core/gpuobj.h`
GPU object abstraction sitting on top of `nvkm_memory` and heap management. `struct nvkm_gpuobj` tracks address, size, optional parent heap, MM node, and map pointer; function table covers acquire/release, 32-bit accessors, and VMM mapping. It integrates object-like GPU-resident allocations used by engines/FIFO/RAMHT. Study note: `NVOBJ_FLAG_ZERO_ALLOC` and `NVOBJ_FLAG_HEAP` signal historical allocation modes; exact policy is in implementations not shown here.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/core/intr.h`
Core interrupt routing model. `struct nvkm_intr` describes a logical interrupt source with backend ops (`pending/unarm/rearm/block/allow/reset`) and a mapping table from subdev/vector to leaf/mask; `nvkm_inth` is a handler registration with priority and allow state. Integration role is device-wide IRQ fanout behind `nvkm_device.intr`. Risk is correctness of leaf/mask mapping and synchronization across arm/block/reset paths.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/core/ioctl.h`
Single exported declaration for `nvkm_ioctl()`. This is the kernel entrypoint for client ioctl dispatch inside NVKM and acts as a narrow ABI boundary. No local policy is visible here.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/core/layout.h`
Macro data file describing the canonical subdevice and engine layout. It enumerates all singleton and instanced components (`NVKM_SUBDEV_*`, `NVKM_ENGINE_*`) and is included multiple times under different macro definitions to generate enums, pointers, and constructor slots. Integration role is structural code generation; risk is very high coupling, because adding/removing entries changes `nvkm_device`, `nvkm_subdev_type`, and chip descriptor layouts.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/core/memory.h`
Abstract memory object API. `struct nvkm_memory` wraps a function table and low-level accessors; helpers expose target/page/bar2/addr/size, map/kmap, refcounting, tag allocation, and accessor macros for 32/64-bit I/O plus bulk read/write/fill. This sits below GPU objects, VMM mapping, firmware staging, FB/instmem, and tag-compression integration. Risks are architecture-specific acquire/release requirements and the subtle distinction between generic ops and `ptrs` accessors.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/core/mm.h`
Generic block allocator used across VRAM, notifier heaps, and tags. `struct nvkm_mm` maintains node/free lists; APIs initialize/finalize regions, allocate from head/tail, free, and dump; inline helpers compute heap size, contiguity, address, and span. Integration role is small-footprint allocator infrastructure. Study note: non-contiguous allocations are represented by linked `nvkm_mm_node::next`, so callers must not assume single-span nodes.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/core/object.h`
Base object model for NVKM. `struct nvkm_object` holds class/handle/client/engine identity plus tree/rbtree links; `nvkm_object_func` defines lifecycle, methods, notification, map/unmap, bind, class enumeration, and uevent hooks. This is the main internal object-dispatch substrate beneath NVIF/ioctl allocations. Risk centers on consistent insertion/removal in the client tree and correct class-specific method routing.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/core/oclass.h`
Constructor/class descriptor types. `nvkm_sclass` describes one exposed class range and constructor; `nvkm_oclass` is the fully resolved construction context carrying parent/client/engine/object/handle info. Integration role is bridging class discovery to concrete object creation. No behavior here, but it is ABI-adjacent because class IDs and version ranges are externally visible.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/core/oproxy.h`
Proxy-object wrapper API. `struct nvkm_oproxy` embeds a base object and points at a backing object; `nvkm_oproxy_func` exposes dual-phase dtor/init/fini arrays, implying mode-dependent behavior. Integration role is object indirection without duplicating full implementations. Risk is lifecycle ordering between proxy and underlying object.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/core/option.h`
Option-parsing helpers for comma-style config/debug strings. `nvkm_stropt`, `nvkm_boolopt`, `nvkm_longopt`, and `nvkm_dbgopt` are used by firmware/device code; `strncasecmpz()` compares unterminated and terminated strings safely by length. Integration role is runtime policy configuration from module/device option strings. Risk is small but global: misparsing changes feature selection and logging.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/core/os.h`
Core OS-utility layer building on `nvif/os.h`. It defines `nvkm_blob`, a destructor helper, and list-search macros that wrap Linux list traversal with predicate filtering. Integration role is portability/convenience glue reused by BIOS/firmware parsers and core structures. Study note: the search macros rely on side effects on iterator variables, so debugging them requires macro expansion awareness.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/core/pci.h`
PCI-flavored `nvkm_device` wrapper. `struct nvkm_device_pci` adds `pci_dev` and suspend state, and `nvkm_device_pci_new()` constructs it. Integration role is one of the platform frontends selected through `nvkm_device_func`; no low-level behavior is shown here.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/core/ramht.h`
RAM hash table API used for handle-to-context lookups on older hardware paths. `struct nvkm_ramht` owns a GPU object and variable-length entry data; helpers create/destroy tables and insert/remove/search entries. It depends on `gpuobj.h` and `nvkm_object`; integration role is channel/object binding support. Risk is classic handle collision/bookkeeping correctness.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/core/subdev.h`
Base class for all subdevices. `struct nvkm_subdev` carries device/type/instance identity, debug level, reference/enable state, interrupt hook, and backpointer slot; `nvkm_subdev_func` defines lifecycle and info/intr methods. Logging macros (`nvkm_*`) are also defined here and depend on both build-time and runtime debug thresholds. This header is structural infrastructure; risks are lock/use-count correctness and widespread macro coupling.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/core/suspend_state.h`
Defines suspend-state enum values: `NVKM_POWEROFF`, `NVKM_SUSPEND`, `NVKM_RUNTIME_SUSPEND`. Integration role is shared lifecycle state tagging across object/subdev/engine/device fini paths.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/core/tegra.h`
Tegra platform wrapper around `nvkm_device`. `struct nvkm_device_tegra` adds MMIO regs, reset/clock/regulator handles, IOMMU allocator state, and speedo metadata; `nvkm_device_tegra_func` exposes IOMMU/reference-clock/VDD requirements. Integration role is SoC-specific device instantiation. Risks are platform-resource dependency mismatches and IOMMU address-space coordination.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/engine/bsp.h`
Prototype header for BSP engine creation. It depends on `engine/xtensa.h` and exports `g84_bsp_new()`, meaning BSP is implemented as or atop the Xtensa engine model for at least this generation. No local behavior beyond constructor exposure.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/engine/ce.h`
Constructor declarations for copy engines across many generations (`gt215` through `ga102`). Dependency on `engine/falcon.h` implies Falcon-backed implementations for these engines. Integration role is chip-specific registration points into the engine layout.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/engine/cipher.h`
Tiny constructor declaration for the cipher engine (`g84_cipher_new`) atop the generic engine base. No local policy; this file mainly documents that cipher exists as a distinct engine/subdevice slot.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/engine/disp.h`
Large display-engine object definition. `struct nvkm_disp` embeds `nvkm_engine`, RM/GSP-side objects/events, connector/head/IOR/output lists, hotplug/vblank/user events, resource masks, RAMHT/instance objects, and channel arrays. Dependencies span engine/object/event/GSP, so this is a major integration node between display hardware, RM/GSP control, and userspace-visible channels. Risks are state complexity, parallel event sources, and per-generation constructor divergence.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/engine/dma.h`
Defines DMA engine objects and DMA objects. `struct nvkm_dmaobj` exposes target/access/start/limit over a base object; `struct nvkm_dma` is the engine wrapper; `nvkm_dmaobj_search()` resolves objects from a client. Integration role is DMA context object support for channels and memory mappings. Risk is user-facing address-range correctness because these objects encode access windows.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/engine/falcon.h`
Engine-side Falcon wrapper. `struct nvkm_falcon` embeds `nvkm_engine` plus firmware memory/core state, mutexes, code/data limits, and a rich `nvkm_falcon_func` table for reset/bind/load/intr behavior; inline register accessors offset through `falcon->addr`. This is the per-engine hardware view paired with the higher-level Falcon framework in `core/falcon.h`. Study note: `owner` vs `user` matters for logging and shared-falcon usage.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/engine/fifo.h`
FIFO/channel core definitions. `struct nvkm_chan` captures per-channel GPU objects, VMM, userd, RAMFC/cache/engine objects, notifier state, RM/GSP objects, and blocking/error flags; `struct nvkm_fifo` owns runlists, channel IDs, nonstall event/inth, timeouts, BAR1 userd, and synchronization primitives. Integration role is central command submission scheduling. Risks are channel lifetime, interrupt races, and interactions with MMU/fault/scheduler code.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/engine/gr.h`
Graphics engine base plus exported zcull metadata. `struct nvkm_gr` embeds `nvkm_engine` and optional `nvkm_gr_zcull_info`; helpers expose unit masks, TLB flush, ctxsw pause/resume, and instance lookup. This is user-ABI relevant because zcull info is later surfaced by `nouveau_abi16.c`. Risk areas are generation-specific constructor sprawl and the fact that `has_zcull_info` gates availability.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/engine/mpeg.h`
Constructor declarations for MPEG engine variants from NV31 to G84. No behavior in-header; integration role is simply exposing chipset-specific implementations into device layout.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/engine/msenc.h`
Empty placeholder header beyond including the engine base. It marks MSENC as a named engine slot in the tree, but no public struct/API is visible here; study note: real details must be elsewhere.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/engine/mspdec.h`
Falcon-backed constructor declarations for MSPDEC generations. Integration role is similar to other video microcontroller engines; the dependence on `engine/falcon.h` signals firmware-driven behavior.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/engine/msppp.h`
Constructor declarations for MSPPP Falcon-backed engines. No local behavior; risk and semantics live entirely in implementations.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/engine/msvld.h`
Constructor declarations for MSVLD across several generations. Same integration pattern as MSPDEC/MSPPP; notable only because ABI16 later special-cases class compatibility for this engine family.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/engine/nvdec.h`
NVDEC engine object combines generic engine and embedded Falcon. `struct nvkm_nvdec` is minimal, so most behavior likely comes from Falcon/common engine ops; constructors are exported for `gm107`, `tu102`, `ga102`. Integration role is decode-engine registration and firmware control.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/engine/nvenc.h`
NVENC mirror of `nvdec.h`: minimal wrapper around engine + Falcon with constructors for `gm107` and `tu102`. Integration role is encode-engine registration; no in-header policy.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/engine/sec.h`
Single constructor declaration for the SEC engine on `g98`, using Falcon-backed engine infrastructure. This is mostly a layout exposure header.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/engine/sec2.h`
SEC2 engine definition. `struct nvkm_sec2` embeds engine + Falcon and adds atomic run/initmsg state, Falcon queue-manager pointers, and work item processing; constructors cover Pascal/Turing/Ampere variants. Integration role is secure microcontroller messaging/boot control. Risks are firmware queue initialization and async work vs atomic state coordination.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/engine/sw.h`
Software engine wrapper. `struct nvkm_sw` is just a generic engine plus a channel list; `nvkm_sw_mthd()` suggests software-method interception keyed by chid/subc/method/data. Integration role is handling class-specific software methods alongside hardware channels. Risk is that software methods can participate in user command streams, so dispatch correctness matters.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/engine/vic.h`
Placeholder header for VIC engine with only `core/engine.h` inclusion. It establishes the named engine slot but exposes no public structs or constructors here.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/engine/vp.h`
Prototype header for VP engine constructors, depending on `engine/xtensa.h`. It indicates VP is Xtensa-based at least for `g84`.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/engine/xtensa.h`
Xtensa microcontroller engine abstraction. `struct nvkm_xtensa` adds a register base and firmware memory to a generic engine; `nvkm_xtensa_func` carries a few fixed fields and exposed classes. Integration role is the shared substrate for older microcontroller-style engines like BSP/VP. Risk is limited in-header, but address constants and firmware object lifetime are key in implementations.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/acr.h`
Authenticated code region / secure firmware manager. `struct nvkm_acr` tracks lists of managed firmware descriptors, WPR memory, VMM/inst objects, and bootstrap state; enums identify managed falcons; `nvkm_acr_lsfw` and `nvkm_acr_lsf_func` encode secure-loader metadata, signatures, bootloader placement, and bootstrap hooks. Integration role is secure boot/loading of Falcon firmware. Risks are high because the structures encode firmware layout, signatures, and boot policy directly.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/bar.h`
BAR subdevice definition. `struct nvkm_bar` tracks BAR2 support, flush helpers, and caching preference; exported functions return BAR1/BAR2 VMMs, reset/init/fini BAR mappings, and flush write-combining state. Integration role is CPU-visible aperture management bridging MMU and host mappings. Risk is cacheability/flush correctness.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/bios.h`
Core BIOS container and access helpers. `struct nvkm_bios` stores raw image, offsets to BMP/BIT tables, and parsed version tuple; helpers checksum, search strings, compare memory, read words, and fetch pointers. Integration role is the root for all later `subdev/bios/*.h` parsers. Risk is raw offset trust: every parser downstream assumes these low-level reads are correct.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/bios/M0203.h`
Parser declarations for BIOS table `M0203`, with top-level entries (`nvbios_M0203T`) and memory-type/group entries (`nvbios_M0203E`). Constants encode RAM technology types such as DDR3/GDDR5/HBM2/GDDR6. Integration role is structured BIOS RAM-configuration discovery. Study note: the API style is consistent across BIOS tables: `*e` locates metadata, `*p` parses payload, `*m` matches.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/bios/M0205.h`
Parser declarations for BIOS table `M0205`, with top-level frequency entries, subentries, and small payload records. It appears to represent a table with nested sections (`T`, `E`, `S`). Integration role is BIOS data extraction; semantic meaning beyond field widths is not exposed here.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/bios/M0209.h`
Parser declarations for BIOS table `M0209`. Exposes entry fields like `bits`, `modulo`, and a large subrecord payload `data[0x200]`, implying large per-entry binary blobs. Risk/study note: this parser family is ABI-sensitive because offsets/sizes must align exactly with firmware table layout.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/bios/P0260.h`
Parser declarations for BIOS table `P0260`, with entry type `E` and extension type `X`, each carrying a single `u32 data`. Integration role is straightforward fixed-format BIOS table access.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/bios/bit.h`
BIT-table lookup API. `struct bit_entry` describes one BIT record (id, version, length, offset), and `bit_entry()` locates it in BIOS. Integration role is foundational for modern BIOS table discovery.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/bios/bmp.h`
Inline accessors for older BMP BIOS tables. `bmp_version()`, `bmp_mem_init_table()`, `bmp_sdr_seq_table()`, and `bmp_ddr_seq_table()` read offsets conditionally based on BMP version. Integration role is compatibility with older BIOS layouts. Risk is low but offset constants are hardcoded.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/bios/boost.h`
Boost-table parser declarations. `nvbios_boostE` models per-pstate min/max clocks; `nvbios_boostS` models per-domain percentage/min/max shaping. Integration role is boost policy extraction for clock/voltage management. Study note: matching helpers suggest multiple lookup modes by pstate and subdomain.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/bios/conn.h`
Strongly typed connector enumeration and connector-table parser. The long `enum dcb_connector_type` documents many physical connector encodings, including HDMI/DP/LVDS/TV/dock forms; parse APIs return `nvbios_connE` with type, HPD, DP, and LCD info. Integration role is display topology interpretation from VBIOS. Risk is semantic drift with vendor docs; the comment already flags one HDMI naming discrepancy.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/bios/cstep.h`
Clock-step table parser declarations. `nvbios_cstepE` maps a pstate to an index; `nvbios_cstepX` carries frequency, voltage, and two unknown bytes. Integration role is extracting clock/voltage step curves for reclocking logic.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/bios/dcb.h`
DCB output table definitions. `struct dcb_output` is rich: output type, connector/bus/head masks, OR/link selection, and per-output unions for SOR/CRT/LVDS/TV/DP/TMDS details; helpers locate, parse, match, and iterate outputs. Integration role is the main display-output description layer. Risks are high because many downstream display decisions rely on these parsed fields.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/bios/disp.h`
Display-script/table parser declarations. It covers a display table, output entries with up to three script indices, output configuration entries (`nvbios_ocfg`), and clock matching helpers. Integration role is wiring VBIOS display configuration and scripts to selected outputs/protocols. Study note: this is a key bridge from parsed DCB outputs to script-driven bringup.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/bios/dp.h`
DisplayPort-specific BIOS parsing. `nvbios_dpout` carries type/mask/flags, five script addresses, and link-compare info; `nvbios_dpcfg` carries training parameters like pre-emphasis and link settings. Integration role is DP link-training policy sourced from VBIOS. Risk is ABI sensitivity of training-script selection.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/bios/extdev.h`
External device enumeration and lookup. It defines known extdev types (thermal/power sensors, HDCP EEPROM, etc.) and parse/find helpers returning bus/address/type. Integration role is discovery of off-chip helpers attached via I2C or similar. Study note: `nvbios_extdev_skip_probe()` hints at policy gating active probing.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/bios/fan.h`
Very small wrapper declaring `nvbios_fan_parse()` and depending on BIOS thermal structures. Integration role is extracting fan-control policy from VBIOS; details live in shared `therm.h` structs.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/bios/gpio.h`
GPIO function table definitions from BIOS. It enumerates function tags (panel power, fan, VID lines, alerts, etc.), logical direction/value flags, and `dcb_gpio_func` fields including a `param` that influences PWM-capable lines. Integration role is mapping logical board functions onto physical GPIOs. Risk is that `param` semantics are partly comment-defined, not type-enforced.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/bios/i2c.h`
BIOS I2C/AUX table definitions. `enum dcb_i2c_type` distinguishes bit-banged and AUX-style links; `dcb_i2c_entry` stores pins/share/AUX channel; parser helpers locate and decode entries. Integration role is constructing display-management buses from BIOS metadata.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/bios/iccsense.h`
BIOS parser types for current/power-sense rails. `pwr_rail_t` aggregates mode, extdev id, resistor set, and config; `nvbios_iccsense` owns a dynamic rail array. Integration role is feeding ICCSENSE subdevice setup from board data.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/bios/image.h`
Simple image enumeration API over BIOS ROM contents. `struct nvbios_image` reports base/size/type/last, and `nvbios_image()` iterates them. Integration role is multi-image VBIOS discovery for option ROM parsing.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/bios/init.h`
VBIOS init-script execution context. `struct nvbios_init` carries current offset, target output/or/link/head, and parser control fields like nesting/repeat/ramcfg; macro `nvbios_init(...)` builds a context and calls `nvbios_exec()`. Integration role is executing BIOS scripts for POST/setup. Risk is script interpreter statefulness and heavy dependence on correct `outp`/head context.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/bios/mxm.h`
Small MXM parser API: locate MXM table and map connector/port to SOR/DDC. Integration role is laptop module-specific display routing support.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/bios/npde.h`
Parser declarations for NPDE records. `nvbios_npdeT` reports image size and final-image marker. Integration role is another option-ROM/image layout helper.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/bios/pcir.h`
PCIR structure parser declarations. `nvbios_pcirT` exposes vendor/device/class/image metadata and end-of-chain marker; helpers locate and parse records. Integration role is standard PCI ROM structure handling.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/bios/perf.h`
Performance table parser. `nvbios_perfE` carries pstate, fan/voltage, multiple domain clocks, script id, and PCIe speed/width; subentries and a small `perf_fan` helper are also defined. Integration role is core VBIOS performance-state extraction. Risk is high because many thermal/clock decisions likely consume this directly.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/bios/pll.h`
PLL description types and parser. `struct nvkm_pll_vals` stores M/N/P values with endianness-aware unions; `enum nvbios_pll_type` names common PLL domains; `struct nvbios_pll` captures min/max/input/VCO constraints and special handling like `max_p_usable`. Integration role is BIOS-driven PLL programming support. Study note: the comment explains an important historical quirk around `log2P` limits.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/bios/pmu.h`
PMU BIOS table parser declarations. It supports simple entry parsing plus `nvbios_pmuR`, which maps PMU boot/code/data addresses and sizes, suggesting firmware-loading metadata extraction. Integration role is PMU firmware placement info.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/bios/power_budget.h`
Power-budget table structs and accessors. `nvbios_power_budget` holds header metadata and a designated cap entry; `nvbios_power_budget_entry` exposes min/avg/max watts. Integration role is board power-limit interpretation from VBIOS.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/bios/ramcfg.h`
Very dense RAM configuration/timing carrier. `struct nvbios_ramcfg` packs many version-specific bitfields for rammap/ramcfg/timing tables plus selected timing slots, and exposes count/index helpers. Integration role is normalization of several generations of memory-configuration BIOS tables into one struct. Risk is high because bitfield layout and version-specific reuse are fragile.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/bios/rammap.h`
RAM map parser APIs built around `nvbios_ramcfg`. It supports locating table metadata, parsing entries directly or from perf data, matching by MHz, and parsing subentries. Integration role is selecting the right memory config for current target clocks.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/bios/therm.h`
Shared thermal/fan BIOS data structures. It models sensor calibration, thresholds, fan trip curves, PWM range, and fan-control mode, with parsers for core/ambient sensors and fan policy. Integration role is the board-data source for `nvkm_therm` and fan control. Risk is that many values are calibration constants, so parse mistakes directly affect thermal safety behavior.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/bios/timing.h`
Timing-table parser declarations that fill `nvbios_ramcfg`. Integration role is the final stage of memory timing extraction. No local policy beyond the standard table API pattern.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/bios/vmap.h`
Voltage-map parser definitions. `nvbios_vmap` holds three max ids; `nvbios_vmap_entry` maps mode/link to min/max and six signed args, implying curve definitions. Integration role is temperature/condition-dependent voltage ceiling mapping for `nvkm_volt`.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/bios/volt.h`
Voltage-table parser declarations. `nvbios_volt` describes GPIO or PWM voltage control with min/max/base and mode-specific parameters; `nvbios_volt_entry` maps voltages to VID values. Integration role is constructing software voltage tables and control method selection.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/bios/vpstate.h`
VP-state table parser. Header struct describes offsets/counts and references to base/boost/TDP ids; entry struct maps pstate to clock MHz. Integration role is another board-data source for performance management.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/bios/xpio.h`
Parser for XPIO tables, with AUX flag definitions and a small `nvbios_xpio` record. Integration role is extra external-I/O description associated with connectors or buses.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/bus.h`
Bus subdevice definition plus hardware-sequencer API. `nvkm_hwsq_*` functions expose a tiny script builder for register writes, waits, vblank waits, and nanosecond delays. Integration role is low-level bus/setup sequencing during init or script execution. Risk is ordering/timing correctness in the sequencer path.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/clk.h`
Clock-management subdevice. It defines many clock domains, cstate/pstate structures, domain descriptors, and `struct nvkm_clk` state including user/perf/display requests, boost mode, work/wait plumbing, and legacy PLL helpers. Integration role is central dynamic reclocking policy fed by BIOS tables and thermal/power inputs. Risks are cross-domain coordination and the many overlapping state sources (`ustate`, `astate`, `dstate`, temperature, boost).

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/devinit.h`
Device-initialization subdevice. `struct nvkm_devinit` tracks whether POST is needed/forced, and exported helpers perform MMIO reads, PLL programming, memory init, and POST execution. Integration role is early hardware bringup using BIOS/script data. Risk is obvious: this code gates safe hardware initialization.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/fault.h`
Fault subdevice definition for GPU MMU/fault-buffer handling. `struct nvkm_fault` owns fault buffers, a pending-event notification path, work for non-replayable faults, and a user class; `nvkm_fault_data` carries address/engine/client/reason metadata. Integration role is MMU fault reporting and userspace notification. Risk is high because decoded fault metadata drives recovery and debugging.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/fb.h`
Framebuffer/memory-controller subdevice and RAM description. `struct nvkm_fb` tracks VPR scrubber firmware, sysmem flush page, RAM object, compression-tag allocator, tile regions, page size, and MMU helper memories; `struct nvkm_ram` describes VRAM heaps, ranks/parts, mode registers, and target/former transition states, with many constructor declarations. Integration role is physical memory management and tiling/compression coordination. Risks include tag allocation synchronization, memory-type semantics, and generation-specific RAM programming.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/fsp.h`
FSP subdevice definition for very new hardware. `struct nvkm_fsp` is a subdevice plus Falcon; exported helpers verify and boot GSP FMC images with hash/public-key/signature material, and constructors exist for GH100/GB100/GB202. Integration role is secure bootstrap support adjacent to GSP/Falcon firmware. Security sensitivity is the main risk.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/fuse.h`
Fuse subdevice wrapper. `struct nvkm_fuse` adds a spinlock over the generic subdev and exports `nvkm_fuse_read()` plus per-generation constructors. Integration role is reading hardware fuse/config bits used by many other subsystems.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/gpio.h`
GPIO subdevice with event support. It depends on BIOS GPIO parsing, exposes reset/find/set/get helpers, and uses `nvkm_event` for edge/toggle notifications. Integration role is board-control lines and hotplug-like signaling. Risk is mapping logical BIOS GPIO tags to physical lines correctly.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/gsp.h`
Very large GSP subdevice interface. `struct nvkm_gsp` aggregates Falcon firmware objects, WPR/heap/radix/SG memory regions, shared-memory command/message queues, internal RM clients/objects, interrupt mappings, BAR/GR metadata, registry RPC state, and debugfs logs; many inline helpers wrap RPC, control, alloc/free, and event creation. Integration role is the embedded RM/GSP control plane for modern GPUs. Risks are extremely high: this header defines message-routing, object-lifetime, and firmware-memory layouts that act like internal ABI contracts.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/i2c.h`
I2C/AUX subdevice and helpers. `nvkm_i2c_bus` and `nvkm_i2c_aux` model bus/AUX channels with mutexes, adapters, enable state, and transfer hooks; `nvkm_i2c` owns lists and event bits; inline helpers implement common register reads/writes and AUX transfers. Integration role is display/DDC/AUX and miscellaneous external-chip communication. Risks are bus arbitration and retry/error handling.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/iccsense.h`
ICCSENSE subdevice definition. It stores sensor/rail lists plus max/critical power and exports a constructor plus `nvkm_iccsense_read_all()`. Integration role is current/power telemetry aggregation sourced partly from BIOS ICCSENSE tables.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/instmem.h`
Instance-memory subdevice. `struct nvkm_instmem` owns preserved/boot lists, reserved size, BAR2/PRAMIN mutex, and special memory objects like VBIOS, RAMHT, RAMRO, RAMFC; APIs create/wrap instance objects and read/write instance memory. Integration role is allocating GPU control structures stored in instance memory. Risks are suspend preservation and shared mapping synchronization.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/ltc.h`
L2/tiling cache subdevice definition. `struct nvkm_ltc` tracks LTC/LTS counts, tag RAM, compression-tag ranges, and ZBC color/depth/stencil tables, with helpers to allocate/retrieve ZBC entries and invalidate/flush cache. Integration role is compression/cache management for FB/MMU/GR. Risk is correctness of tag and ZBC programming across engines.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/mc.h`
Master-control subdevice wrapper. `struct nvkm_mc` embeds `nvkm_intr`; exported helpers enable/disable/reset subdevices and manage interrupt masks. Integration role is power/reset/interrupt gating for device blocks. This is a central control surface, so wrong type/instance mapping is dangerous.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/mmu.h`
Kernel MMU/VMM core. `struct nvkm_vma` tracks allocation, mapping, sparse, page-type, busy/mapped, compression-tag, and memory-reference state; `struct nvkm_vmm` manages free/root trees, managed regions, page tables, join lists, engine refs, replay, and optional RM/GSP objects; `struct nvkm_mmu` describes heap/type capabilities and owns global VMM/invalidations. Integration role is core virtual-address management below NVIF `vmm.h`. Risks are extensive: allocation/tree invariants, page-table reference counts, sparse semantics, and cross-engine invalidation.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/mxm.h`
Single constructor declaration for MXM subdevice on `nv50`. Integration role is MXM-specific board support; no local structure is exposed.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/pci.h`
PCI subdevice definition. `struct nvkm_pci` carries AGP details, negotiated PCIe speed/width, and MSI state; helpers read/write config space, manage ROM shadowing, and set PCIe link parameters. Integration role is bus-level configuration and speed control. Risk is direct config-space manipulation and AGP/PCIe mode handling.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/pmu.h`
PMU subdevice definition. It embeds a Falcon plus high/low-priority command queues, a message queue, WPR-ready completion, send buffer state, and receive work/wait structures; helpers send PMU messages, control PGOB, and expose MEMX script-building operations. Integration role is firmware-mediated power/memory management. Risks are queue protocol correctness and synchronization between host workqueues and firmware replies.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/privring.h`
Prototype-only header exposing per-generation privileged-ring subdevices. Integration role is registration of a hardware block used internally for secure/privileged register access or routing; no local semantics are shown.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/therm.h`
Thermal-management subdevice. `struct nvkm_therm` includes alarms, trip state, fan control hooks, BIOS sensor data, emergency callbacks, I2C sensor client, attribute accessors, and clock-gating state; enums define threshold directions, attributes, and fan modes. Integration role is thermal monitoring, throttling, and fan management. Risks are safety-critical threshold handling and interaction with clock/voltage policies.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/timer.h`
NVKM timer/alarm subsystem. `struct nvkm_alarm` and `nvkm_timer` manage scheduled callbacks; `nvkm_timer_wait_*` plus `nvkm_nsec/usec/msec` macros provide GPU-time-based polling with optional timeout warnings (`NVKM_DELAY` suppresses warning). Integration role is shared timing for waits and deferred work across subdevices. Study note: compare this with `nvif/timer.h`; the kernel variant adds warning behavior and register-wait helpers.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/top.h`
TOP subdevice definitions for hardware block topology discovery. `struct nvkm_top_device` maps subdev type/instance to addresses, fault ids, runlists, reset ids, and interrupt ids; helpers parse tables and translate between ids and subdevices. Integration role is dynamic hardware-topology lookup for newer chips. Risk is topology-table accuracy because many other subsystems depend on these mappings.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/vfn.h`
VFN subdevice definition with private/user address registers, interrupt routing, and a user oclass. Integration role appears to be virtualization/function management on newer chips. No local behavior is shown beyond constructor exposure.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/vga.h`
Legacy VGA port access helpers. It exports indexed and direct accessors for ports, sequencer, graphics, CRTC, ownership, and lock control. Integration role is old display initialization/compatibility paths. Risk is obvious hardware specificity and legacy-state interference.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/volt.h`
Voltage-control subdevice. `struct nvkm_volt` stores VID mapping, min/max uV, voltage-map ids, and board speedo; helpers query map values, current voltage, and set voltage by id/temperature/condition. Integration role is dynamic voltage selection paired with BIOS voltage/vmap tables. Risk is hardware safety and board-specific VID correctness.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvrm/nvtypes.h`
Small type-compatibility header for RM-facing code. It aliases Linux integer types to `NvU*`/`NvV32`, defines alignment macros, handle/length/status typedefs, and declares `rpc_generic_union`. Integration role is binary-structure compatibility with NVIDIA RM-style interfaces. Risk is ABI layout sensitivity, especially around `NvP64` and alignment macros.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_abi16.c`
Compatibility implementation for the old ABI16 DRM userspace API. It lazily creates per-file `nouveau_abi16` state, tracks channels and NVIF-created objects, exposes old ioctls for params/zcull/channel/grobj/notifier allocation/free, and bridges a restricted `DRM_NOUVEAU_NVIF` path through `nouveau_abi16_ioctl_*` helpers. Dependencies are broad: NVIF classes/ioctls, GEM/VMM/channel/scheduler code, NVKM MM allocator, and DRM file locking; integration role is preserving legacy userspace while constraining it to device and engine-object use. Main risks are legacy ABI quirks and object/channel lifetime management under `cli->mutex`; notable compatibility hacks include engine-class remapping, CE workarounds on Volta/Turing, and intentional UVMM disabling when ABI16 is used.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_abi16.h`
Header for the ABI16 compatibility layer. It declares ioctl handlers, the notifier/channel/root tracking structs, helper APIs, legacy GEM-domain flags, and DRM ioctl numbers for several ABI16 commands. Integration role is defining the internal and external shape of the compatibility interface; this is ABI-relevant because the ioctl numbers and payload structs are user-facing.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_acpi.c`
ACPI integration for Optimus/DSM, switcheroo, ACPI EDID, and ACPI video backlight registration. It detects NVIDIA-specific DSM GUIDs, probes display-class PCI devices for mux/Optimus support, registers/unregisters a `vga_switcheroo_handler`, issues Optimus powerdown DSM calls, and provides ACPI helpers for panel EDID/backlight policy. Dependencies include PCI, ACPI, MXM WMI, VGA switcheroo, DRM EDID, and ACPI video; integration role is platform firmware coordination on laptops. Risks are platform-specific `_DSM` behavior, GUID/version assumptions, and the fallback split between mux DSM, Optimus DSM, and PR3 power resources.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_acpi.h`
Public declarations and stubs for ACPI helpers. When `CONFIG_ACPI && CONFIG_X86` is enabled it exposes Optimus/DSM, EDID, and ACPI-video functions; otherwise it provides inert inline fallbacks. Integration role is keeping ACPI-dependent code buildable and feature-gated at compile time.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_backlight.c`
Backlight registration and brightness control. It allocates unique `nv_backlight*` names with `ida`, supports old NV40 register-based brightness, newer NV50+ `nvif_outp_bl_get/set` paths, and eDP AUX/DPCD backlight control under DRM modeset locks; if native backlight should not be used, it falls back to ACPI video backlight registration. Dependencies span Apple GMUX, Linux backlight, DRM modeset/probe/DP helpers, NVIF output brightness methods, and ACPI policy. Risks are lock ordering in the eDP callbacks, connector-detection timing noted in the FIXME, and mixed control paths between hardware PWM/register control, DPCD AUX, and ACPI backlight fallback.
