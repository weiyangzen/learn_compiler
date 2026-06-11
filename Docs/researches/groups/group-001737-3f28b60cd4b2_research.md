## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/core/mm.c`
- Purpose: in-kernel range allocator for NVKM heaps, maintaining a global node list plus a free-list view over reusable regions.
- Important symbols: `nvkm_mm_head()` and `nvkm_mm_tail()` allocate from the front/back of free regions with heap/type/size/alignment constraints; `nvkm_mm_free()` merges adjacent `NVKM_MM_TYPE_NONE` regions; `nvkm_mm_init()` can append new heap segments and insert `NVKM_MM_TYPE_HOLE` gaps; `nvkm_mm_fini()` checks allocator cleanliness before teardown.
- Dependencies/integration: relies on `struct nvkm_mm`, `struct nvkm_mm_node`, list primitives, `roundup()/rounddown()`, and Linux allocators. Other NVKM subsystems can use it for GPU memory/address-space bookkeeping where block alignment and neighboring allocation type matter.
- Risks/study notes: `align` is turned into `mask = align - 1` without local validation, so callers appear expected to supply a power-of-two nonzero alignment. Region splitting is allocation-failure sensitive (`region_head()/region_tail()` can return `NULL`). Cleanup correctness depends on `type` transitions and dual list membership staying consistent.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/core/object.c`
- Purpose: core NVKM object lifecycle and dispatch layer, including object lookup, RB-tree insertion/removal, method forwarding, and parent/child init-fini-destroy ordering.
- Important symbols: `nvkm_object_search()` resolves a client handle under `client->obj_lock`; `nvkm_object_insert()/remove()` manage the client RB-tree; `nvkm_object_mthd()/ntfy()/map()/unmap()/bind()` are thin vtable dispatchers; `nvkm_object_init()` and `nvkm_object_fini()` recursively walk `object->tree`; `nvkm_object_del()` performs dtor, RB removal, list removal, and free.
- Dependencies/integration: depends on `nvkm_client`, `nvkm_engine`, object vtables (`struct nvkm_object_func`), Linux RB tree and list APIs, and debug/error logging helpers. This is the common base for user-visible and internal object classes.
- Risks/study notes: suspend-time rollback is asymmetric and subtle: `nvkm_object_fini()` can restart failed objects/children only when suspend is requested. `nvkm_object_new_()` only supports `size == 0`; nonzero `size` returns `-ENOSYS`, so class constructors needing variable payloads must bypass it.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/core/oproxy.c`
- Purpose: proxy object wrapper that exposes another `nvkm_object` through an alternate lifecycle and optional pre/post hooks.
- Important symbols: forwarding handlers `nvkm_oproxy_mthd()/ntfy()/map()/unmap()/bind()/sclass()/uevent()` delegate to `oproxy->object`; `nvkm_oproxy_init()/fini()/dtor()` sandwich inner object operations with `oproxy->func->{init,fini,dtor}[0/1]`; `nvkm_oproxy_func` is the proxy vtable.
- Dependencies/integration: built on top of `nvkm_object`; requires `struct nvkm_oproxy` and `struct nvkm_oproxy_func` from `core/oproxy.h`. Likely used when a class wants to interpose policy or setup/teardown around an existing object implementation.
- Risks/study notes: proxy init/fini directly call the wrapped object’s `func->init/fini` rather than `nvkm_object_init/fini`, so child-tree recursion is not added here. `unmap()` tolerates a missing wrapped object, implying the dtor path can null it before higher layers stop touching the proxy.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/core/option.c`
- Purpose: parser helpers for comma-separated `key=value` driver option strings.
- Important symbols: `nvkm_stropt()` locates an option value and returns its substring plus length; `nvkm_boolopt()` interprets common boolean spellings; `nvkm_longopt()` parses integer values via `kstrtol`; `nvkm_dbgopt()` parses debug-level selections, optionally scoped by subcomponent.
- Dependencies/integration: depends on string helpers (`strcspn`, `strncasecmpz`), kernel memory/string conversion helpers, and debug level constants from `core/debug.h`. Used throughout device/subdev creation for `cfgopt` and `dbgopt`.
- Risks/study notes: parser behavior is permissive and substring-length based; malformed inputs usually fall back to defaults rather than erroring. `nvkm_dbgopt()` has a small state machine (`mode`) whose semantics are easy to misread: tokens after `sub=` only affect that subcomponent until the next comma-separated group.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/core/ramht.c`
- Purpose: RAM hash table manager mapping `(chid, handle)` pairs to GPU object instances and writing corresponding hardware table entries.
- Important symbols: `nvkm_ramht_hash()` folds handle bits and channel id into a table index; `nvkm_ramht_search()` and `nvkm_ramht_insert()` use linear probing; `nvkm_ramht_update()` binds an object to a GPU object, derives an instance address, updates the CPU shadow array, and writes two 32-bit hardware words; `nvkm_ramht_new()/del()` allocate and destroy the structure and backing GPU object.
- Dependencies/integration: uses `nvkm_gpuobj`, `nvkm_object_bind()`, `nvkm_device->card_type` to choose address encoding, and MMIO-like GPU object map/write helpers. This is part of FIFO/channel object lookup plumbing.
- Risks/study notes: probing never relocates entries on delete; removal just clears the slot, so correctness assumes no tombstone semantics are needed beyond linear scan over full table. The `addr` shift convention (`context |= inst << -addr` vs `>> addr`) is ABI-sensitive and easy to misuse at call sites.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/core/subdev.c`
- Purpose: common subdevice framework covering naming, debug-level selection, one-time init, runtime refcounted init/fini, destruction, and interrupt/info dispatch.
- Important symbols: `nvkm_subdev_type[]` is generated from `core/layout.h`; `nvkm_subdev_init_()` enforces `oneinit` then `init`; `nvkm_subdev_ref()/unref()` gate subdevice enablement with a refcount and mutex; `nvkm_subdev_fini()` resets hardware through `nvkm_mc_reset()` after optional driver-specific fini; `__nvkm_subdev_ctor()` assigns identity and initial user count.
- Dependencies/integration: tied to `nvkm_device`, `nvkm_mc_reset`, option parsing for per-subdev debug levels, and layout metadata. All engines and non-engine subdevices are built on this state machine.
- Risks/study notes: refcount semantics are subtle because ctor seeds `refcount = 1`, while `nvkm_subdev_init()` skips work if the count is zero. Error paths in `nvkm_subdev_ref()` intentionally initialize under the mutex before publishing a live refcount.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/core/uevent.c`
- Purpose: generic user-event object that exposes block/allow controls and bridges NVKM event notifications into client callbacks or default client event delivery.
- Important symbols: local `struct nvkm_uevent` stores parent object, callback, wait flag, notification node, and `allowed` state; `nvkm_uevent_mthd()` handles `NVIF_EVENT_V0_ALLOW/BLOCK`; `nvkm_uevent_add()` attaches to an `nvkm_event`; `nvkm_uevent_ntfy()` dispatches to a custom callback or `client->event()`.
- Dependencies/integration: depends on `core/event.h`, `core/client.h`, `nvif/if000e.h`, and the parent object’s `func->uevent` constructor hook. It is the object-side wrapper around lower-level `nvkm_event_ntfy_*` primitives.
- Risks/study notes: `nvkm_uevent_new()` validates only version 0 and forwards the remainder of the payload to `parent->func->uevent`; ABI mismatches here surface as `-ENOSYS`. `allowed` is mirrored in both `atomic_t` and notifier block state, so reinit/fini ordering matters.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/Kbuild`
- Purpose: top-level build manifest for NVKM engine objects.
- Important symbols/configuration: always builds `falcon.o` and `xtensa.o`, then includes per-engine `Kbuild` fragments for BSP, CE, cipher, device, display, DMA, FIFO, GR, video blocks, security blocks, software, VIC, and VP.
- Dependencies/integration: this is pure Kbuild composition; it controls which engine sources become part of the `nvkm-y` object list.
- Risks/study notes: inclusion order matters for object aggregation only, not runtime behavior. Any missing sub-`Kbuild` would silently drop an engine family from the build graph.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/bsp/Kbuild`
- Purpose: build manifest for BSP engine support in this subset.
- Important symbols/configuration: adds only `nvkm/engine/bsp/g84.o`.
- Dependencies/integration: implies this subset exposes a single BSP implementation source, with chipset selection handled elsewhere.
- Risks/study notes: support breadth is determined outside this file; this fragment only says which object file is compiled, not which devices instantiate it.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/bsp/g84.c`
- Purpose: defines the G84-family BSP engine as an `xtensa`-based engine instance.
- Important symbols: `g84_bsp` sets firmware/engine parameters such as `.fifo_val`, `.unkd28`, and exposes `NV74_BSP` in `.sclass`; `g84_bsp_new()` calls `nvkm_xtensa_new_()` with a base address of `0x103000` and a chipset-specific boolean (`device->chipset != 0x92`).
- Dependencies/integration: depends on the generic BSP engine header and `nvkm_xtensa_new_()`. Device creation tables select this constructor for several G8x/G9x chipsets.
- Risks/study notes: `.unkd28` is opaque in this file; its correctness is hardware-contract sensitive. The `chipset != 0x92` flag looks like a per-chip quirk gate and is worth tracing in `nvkm_xtensa_new_()` when studying init differences.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/ce/Kbuild`
- Purpose: build manifest for copy-engine implementations across GPU generations.
- Important symbols/configuration: compiles CE engines for `gt215`, `gf100`, `gk104`, `gm107`, `gm200`, `gp100`, `gp102`, `gv100`, `tu102`, `ga100`, `ga102`, and `gb202`.
- Dependencies/integration: paired with device chipset tables in `engine/device/base.c`, which decide which constructor and instance bitmask are used at runtime.
- Risks/study notes: inclusion of a source here does not imply all kernels/devices use it; runtime constructor selection is data-driven elsewhere.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/ce/fuc/gf100.fuc3.h`
- Purpose: embedded firmware blob for the GF100 CE falcon, split into context data defaults (`gf100_ce_data[]`) and instruction words (`gf100_ce_code[]`).
- Important symbols/configuration: the data table documents context layout fields such as source/destination addresses, pitches, tiling, swizzle constants, counters, and a dispatch table at offset `0x0100`; the code table contains labeled entry points like `main`, `dispatch`, `cmd_exec`, `cmd_exec_query`, and `cmd_wrcache_flush`.
- Dependencies/integration: consumed by `gf100.c` through `struct nvkm_falcon_func`. This file is effectively binary-tooling/ABI content: offsets and method decoding tables must match hardware command formats.
- Risks/study notes: no C logic validates these tables. Any mismatch between labels/comments and actual microcode words would only fail at runtime. For research, treat comments as the main readable ABI map.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/ce/fuc/gt215.fuc3.h`
- Purpose: embedded firmware blob for the GT215 CE falcon, again split into context defaults and microcode instruction words.
- Important symbols/configuration: context layout differs slightly from GF100, including explicit DMA object slots (`ctx_dma_query/src/dst`) and a `dispatch_dma` section in the dispatch table; code labels include `cmd_dma`, `cmd_exec_*`, and context-switch routines.
- Dependencies/integration: consumed by `gt215.c` through `struct nvkm_falcon_func`; comments expose the firmware ABI surface that CE method handlers expect.
- Risks/study notes: this is effectively generated/assembled content. Changes must preserve register/method offsets exactly. Comparing with `gf100.fuc3.h` is useful for studying architectural evolution from GT215 to Fermi.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/ce/ga100.c`
- Purpose: Ampere GA100 CE engine wrapper using the newer interrupt abstraction (`nvkm_inth`) instead of falcon microcode tables.
- Important symbols: `ga100_ce_intr()` is a stub that only logs `"intr"` and returns `IRQ_NONE`; `ga100_ce_nonstall()` reads a per-instance status register at `0x104424 + inst*0x80`; `ga100_ce_oneinit()` fetches an interrupt vector from `0x10442c + inst*0x80` and registers it with `device->vfn->intr`; `ga100_ce_new()` rejects GSP-RM mode via `nvkm_gsp_rm()`.
- Dependencies/integration: depends on `subdev/gsp.h`, `subdev/vfn.h`, shared CE helpers declared in `priv.h`, and `gv100_ce_cclass` for channel-object binding.
- Risks/study notes: the interrupt handler is visibly unfinished. The GSP-RM gate means this path is only for a non-GSP runtime model. Vector-based IRQ wiring suggests a substantially different CE backend from pre-Ampere MMIO polling.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/ce/ga102.c`
- Purpose: GA10x CE variant built almost entirely by reusing GA100 lifecycle code while exposing a different class list.
- Important symbols: `ga102_ce` reuses `ga100_ce_oneinit/init/fini/nonstall` and `gv100_ce_cclass`, but exposes two user classes: `AMPERE_DMA_COPY_A` and `AMPERE_DMA_COPY_B`; `ga102_ce_new()` also blocks when `nvkm_gsp_rm(device->gsp)` is active.
- Dependencies/integration: depends on GA100 helpers from `priv.h` and on GSP presence checks.
- Risks/study notes: functionality divergence from GA100 is encoded only in class exposure here; any hardware-specific differences must live in reused helpers or elsewhere. That makes this file a thin configuration layer.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/ce/gb202.c`
- Purpose: minimal Blackwell-era helper exposing a CE-related register field reader.
- Important symbols: `gb202_ce_grce_mask()` reads `NV_CE_GRCE_MASK` and extracts `GRCE_MASK.VALUE` with `NVVAL_GET`.
- Dependencies/integration: depends on generated register-field headers `nvhw/drf.h` and `nvhw/ref/gb202/dev_ce.h`. This is low-level register ABI glue, not a full engine definition.
- Risks/study notes: the file does only field extraction; correctness is entirely defined by the referenced register macros. The 2025 copyright stands out as newer than neighboring files.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/ce/gf100.c`
- Purpose: Fermi CE falcon engine definitions for two class variants sharing the same firmware image.
- Important symbols: `gf100_ce_init()` writes the engine instance to `addr + 0x084`; `gf100_ce0` and `gf100_ce1` share `gf100_ce_code/data`, `gt215_ce_intr`, and init hook, but export different `sclass` values (`FERMI_DMA` vs `FERMI_DECOMPRESS`); `gf100_ce_new()` chooses the variant by `inst`.
- Dependencies/integration: depends on the falcon framework, bundled firmware header, and GT215 interrupt decoder.
- Risks/study notes: instance number drives class semantics, not just address selection. The reuse of `gt215_ce_intr` implies error-report decoding remained compatible enough across these generations.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/ce/gk104.c`
- Purpose: Kepler CE engine with direct MMIO interrupt handling and launch error decoding.
- Important symbols: `gk104_ce_launcherr_report[]` names error codes; `gk104_ce_intr_launcherr()` reads `0x104f14 + base`; `gk104_ce_intr()` reads mask/status registers at `0x104904/0x104908 + base`, handles `BLOCKPIPE`, `NONBLOCKPIPE`, and `LAUNCHERR`, and acks bits; `gk104_ce_new()` creates a generic engine exposing `KEPLER_DMA_COPY_A`.
- Dependencies/integration: uses `nvkm_enum_find()` for readable logging and the common engine framework.
- Risks/study notes: unrecognized interrupt bits are still acked after logging. Register spacing here is `0x1000` per instance, unlike later `0x80` layouts in Pascal/Ampere.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/ce/gm107.c`
- Purpose: Maxwell GM107 CE configuration layer reusing the Kepler interrupt path.
- Important symbols: `gm107_ce` keeps `.intr = gk104_ce_intr` and adds both `KEPLER_DMA_COPY_A` and `MAXWELL_DMA_COPY_A` classes; `gm107_ce_new()` is a thin `nvkm_engine_new_()` wrapper.
- Dependencies/integration: depends on generic engine code plus shared interrupt handling from `gk104.c`.
- Risks/study notes: multi-class exposure suggests compatibility with older user interfaces. There is no GM107-specific register logic visible here.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/ce/gm200.c`
- Purpose: GM200-family CE configuration layer.
- Important symbols: `gm200_ce` reuses `gk104_ce_intr` and exposes only `MAXWELL_DMA_COPY_A`; `gm200_ce_new()` is a minimal constructor wrapper.
- Dependencies/integration: same generic engine path as GM107 but with a narrower class set.
- Risks/study notes: this file is purely declarative; any GM200-specific interrupt or binding differences are not present in the visible code.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/ce/gp100.c`
- Purpose: Pascal CE engine with a revised interrupt register layout and updated launch error table.
- Important symbols: `gp100_ce_launcherr_report[]` adds Pascal-specific reasons like `INVALID_ALIGNMENT`, `NO_RESOURCES`, and `INVALID_CONFIG`; `gp100_ce_intr()` uses base stride `0x80` and registers `0x10440c/0x104410/0x104418`; comments mark `BLOCKPIPE`/`NONBLOCKPIPE` meanings as guesses; `gp100_ce_new()` exposes `PASCAL_DMA_COPY_A`.
- Dependencies/integration: uses `nvkm_enum_find()` and the generic engine framework.
- Risks/study notes: the `//XXX: guess` comments are important: some interrupt-bit semantics are uncertain in-source. That uncertainty propagates to log interpretation and possibly ack strategy.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/ce/gp102.c`
- Purpose: GP102-family CE configuration using the Pascal interrupt handler with a different class matrix.
- Important symbols: `gp102_ce` sets `.intr = gp100_ce_intr` and exports both `PASCAL_DMA_COPY_B` and `PASCAL_DMA_COPY_A`; `gp102_ce_new()` is a thin constructor.
- Dependencies/integration: selected by multiple Pascal chipset entries in `device/base.c` with varying instance masks.
- Risks/study notes: order of `sclass` entries may matter to userspace enumeration expectations. No unique register behavior is present here.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/ce/gt215.c`
- Purpose: GT215 copy engine implemented as a falcon microcontroller with custom dispatch-error reporting.
- Important symbols: `gt215_ce_isr_error_name[]` maps small status codes; `gt215_ce_intr()` reads status/address/data registers, decodes method/subchannel, resolves the channel via `nvkm_chan_get_inst()`, and logs contextual errors; `gt215_ce` packages the firmware blobs and exposes `GT212_DMA`; `gt215_ce_new()` creates a falcon at `0x104000`.
- Dependencies/integration: depends on falcon framework, firmware header, FIFO/channel lookup, client/gpuobj helpers, and enum formatting.
- Risks/study notes: constructor hardcodes `inst = -1`, so this path appears single-instance despite accepting an `inst` parameter. The interrupt path assumes channel instance addresses are left-shifted by 12.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/ce/gv100.c`
- Purpose: Volta CE engine plus a special channel-class bind hook for allocating a fault method buffer.
- Important symbols: `gv100_ce_cclass_bind()` reads `0x104028` (`NV_PCE_PCE_MAP` comment), computes a size from bit population and fixed magic constants, rounds to page size, and allocates a GPU object; `gv100_ce_cclass` exposes that bind hook; `gv100_ce` reuses `gp100_ce_intr` and exports `VOLTA_DMA_COPY_A`.
- Dependencies/integration: depends on `nvkm_gpuobj_new()`, `hweight32()`, and generic engine/object infrastructure.
- Risks/study notes: the size formula is explicitly described as coming from `nvgpu`, not derived locally. This is ABI-sensitive glue: wrong sizing would break CE fault-method interactions.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/ce/priv.h`
- Purpose: private CE-family declarations shared across CE implementation files.
- Important symbols/configuration: forward declarations for constructor helpers (`r535_ce_new`, `ga100_ce_*`), interrupt handlers (`gt215_ce_intr`, `gk104_ce_intr`, `gp100_ce_intr`), shared class object `gv100_ce_cclass`, and helper `gb202_ce_grce_mask()`.
- Dependencies/integration: includes the public `engine/ce.h`; acts as the local contract among CE sources.
- Risks/study notes: `r535_ce_new` is declared but not defined in the visible subset, so CE support extends beyond the files shown.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/ce/tu102.c`
- Purpose: Turing CE engine definition reusing Pascal/Volta support pieces while gating on GSP-RM mode.
- Important symbols: `tu102_ce` uses `gp100_ce_intr`, `gv100_ce_cclass`, and exposes `TURING_DMA_COPY_A`; `tu102_ce_new()` returns `-ENODEV` when `nvkm_gsp_rm(device->gsp)` is true.
- Dependencies/integration: depends on `subdev/gsp.h` and shared CE helpers.
- Risks/study notes: like GA10x, this file is mostly policy/configuration. The GSP-RM exclusion implies a different control path exists elsewhere for those systems.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/cipher/Kbuild`
- Purpose: build manifest for the cipher engine in this subset.
- Important symbols/configuration: compiles only `nvkm/engine/cipher/g84.o`.
- Dependencies/integration: runtime availability still depends on device chipset tables.
- Risks/study notes: narrow manifest suggests a single implementation covers all supported cipher-capable devices in this slice.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/cipher/g84.c`
- Purpose: G84 cipher engine implementation with object/class binding helpers, interrupt decoding, and init-time interrupt enablement.
- Important symbols: `g84_cipher_oclass_bind()` allocates a 16-byte GPU object and writes class/zeroed fields; `g84_cipher_cclass_bind()` allocates a 256-byte zeroed context object; `g84_cipher_intr()` reads status/method/data/instance registers, resolves the channel, prints decoded bitfields, then acks and pokes `0x10200c`; `g84_cipher_init()` enables/acks interrupts; `g84_cipher` exposes `NV74_CIPHER`.
- Dependencies/integration: uses `nvkm_gpuobj`, FIFO channel lookup, bitfield formatting, and the generic engine/object frameworks.
- Risks/study notes: the object bind layouts are raw hardware contracts encoded by fixed sizes and offsets. The interrupt clear sequence uses magic register values with no symbolic register names here.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/device/Kbuild`
- Purpose: build manifest for device-level engine/support sources.
- Important symbols/configuration: compiles `acpi.o`, `base.o`, `ctrl.o`, `pci.o`, `tegra.o`, and `user.o`.
- Dependencies/integration: this fragment assembles the core device bring-up/control plane pieces.
- Risks/study notes: only a subset of those compiled sources is shown here; `pci.o`, `tegra.o`, and `user.o` behaviors are out of scope for this work item.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/device/acpi.c`
- Purpose: optional ACPI notifier integration so NVKM can react to AC adapter power-source events.
- Important symbols: under `CONFIG_ACPI`, `nvkm_acpi_ntfy()` checks `info->device_class == "ac_adapter"` and calls `nvkm_clk_pwrsrc(device)`; `nvkm_acpi_init()/fini()` register and unregister `device->acpi.nb`.
- Dependencies/integration: depends on ACPI notifier APIs and `subdev/clk.h`. Device init/fini in `base.c` call these hooks around full-device lifecycle.
- Risks/study notes: non-ACPI builds compile to no-op wrappers. The notifier only reacts to one device class string.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/device/acpi.h`
- Purpose: small header declaring the ACPI init/fini hooks for `struct nvkm_device`.
- Important symbols/configuration: forward declares `struct nvkm_device`; includes `core/os.h`; exports `nvkm_acpi_init()` and `nvkm_acpi_fini()`.
- Dependencies/integration: included by device base code.
- Risks/study notes: no conditional prototypes; the implementation itself handles `CONFIG_ACPI`.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/device/base.c`
- Purpose: central NVKM device registry and bring-up/teardown code, plus the chipset-to-subdevice constructor database for a very large set of NVIDIA GPUs.
- Important symbols: global `nv_devices` list guarded by `nv_devices_mutex`; hundreds of `static const struct nvkm_device_chip` tables map chipset IDs to constructor functions and instance bitmasks; `nvkm_device_ctor()` maps BAR0 PRI, normalizes endianness, identifies chipset/card type from `boot0`, handles `NvChipset` override and `NvEnableUnsupportedChipsets`, derives crystal frequency from straps, instantiates subdevices via `core/layout.h` macros, and installs interrupts; `nvkm_device_init()/fini()/del()` coordinate whole-device lifecycle, subdevice ordering, ACPI hooks, interrupt arm/unarm, and rollback.
- Dependencies/integration: this is the integration hub for almost every NVKM subdevice family. It depends on option parsing, BIOS/therm/devinit/top/fb helpers, ACPI hooks, interrupt infrastructure, and the generated layout macros that know which `device->ptr` member corresponds to each subdevice type.
- Risks/study notes: this file is extremely ABI- and ordering-sensitive. Visible sharp edges include raw register probing during endianness detection, long switch tables that must stay synchronized with constructor availability, and macro-driven subdevice instantiation that is hard to reason about without `core/layout.h`. For study, focus on `nvkm_device_ctor()`, the `NVKM_LAYOUT_*` macros, and lifecycle ordering before reading individual chipset tables.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/device/ctrl.c`
- Purpose: implementation of the NVKM control object for userspace power-state queries and user power-state selection.
- Important symbols: `nvkm_control_mthd_pstate_info()` reports state counts and current AC/DC policy; `nvkm_control_mthd_pstate_attr()` enumerates clock domains, returns min/max MHz for a selected pstate/current state, and advances `index` to the next domain; `nvkm_control_mthd_pstate_user()` applies requested user state via `nvkm_clk_ustate()`; `nvkm_control_mthd()` dispatches `NVIF_CONTROL_PSTATE_*`; `nvkm_control_oclass` binds the object to `NVIF_CLASS_CONTROL`.
- Dependencies/integration: depends on `nvif` ioctl/unpack helpers and on `struct nvkm_clk` state/domain structures. This is a userspace-facing object layered over the core object system.
- Risks/study notes: ABI validation is strict on versions and enum ranges, but absent clocks degrade to `-ENODEV` or sentinel values. The domain iteration logic uses `mname` presence to filter visible domains, so userspace ordering is defined by the clock domain table layout.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/device/ctrl.h`
- Purpose: private header for the device control object.
- Important symbols/configuration: `nvkm_control(p)` container macro, `struct nvkm_control` embedding `struct nvkm_object` plus `struct nvkm_device *device`, and `extern const struct nvkm_device_oclass nvkm_control_oclass`.
- Dependencies/integration: bridges `ctrl.c` into the device/object framework.
- Risks/study notes: minimal header; most behavior lives in the method handlers in `ctrl.c`.
