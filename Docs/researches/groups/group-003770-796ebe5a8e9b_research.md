## `sources/bpf-next/include/linux/kvm_host.h`
Defines the core in-kernel KVM host interface: VM/vCPU structs (`struct kvm`, `struct kvm_vcpu`, `struct kvm_memory_slot`, `struct kvm_memslots`), request bits, guest enter/exit helpers, memslot iteration/lookups, guest memory access APIs, IRQ routing/device hooks, MMU invalidation helpers, and stats descriptors. It depends on generic kernel concurrency/MM (`SRCU`, RCU, xarray, interval/rb trees, MMU notifier, irqfd, dirty ring) plus arch overlays from `<asm/kvm_host.h>` and `<linux/kvm_types.h>`.

Integration-wise this is the central contract between generic KVM code and architecture backends: arch code fills `kvm_arch_*` hooks, generic code manages lifecycle, memslots, guest memory translation, requests, and userspace ABI plumbing. Main risks are memory-ordering and lock-order bugs (`requests`, guest mode transitions, MMU invalidation sequencing, memslot generation handling), stale cached mappings (`gfn_to_pfn_cache`, `last_used_slot`), and config-dependent behavior hidden behind many `#ifdef`s; study the inline barriers/macros (`kvm_make_request`, `mmu_invalidate_retry*`, memslot generation bits) before reading implementations.

## `sources/bpf-next/include/linux/kvm_irqfd.h`
Declares internal irqfd/resampler objects used to inject eventfd-triggered interrupts into guests. Key types are `struct kvm_kernel_irqfd_resampler` for shared level-trigger deassert/resample tracking and `struct kvm_kernel_irqfd` for eventfd wait state, routing entry fast path, work items, irq bypass, and optional vCPU association.

It depends on `kvm_host.h`, poll/eventfd/workqueue/irq bypass infrastructure, and plugs into KVM IRQ routing/ack notifier paths. Risk areas are RCU/list lifetime and split locking (`irqfds.lock`, `resampler_lock`, `seqcount_spinlock_t irq_entry_sc`) because fast injection paths read routing while teardown and resampler sharing mutate it concurrently.

## `sources/bpf-next/include/linux/kvm_para.h`
Tiny paravirt helper header exposing `kvm_para_has_feature()` and `kvm_para_has_hint()`, both wrappers over arch-provided feature/hint bitmasks from `uapi/linux/kvm_para.h`. Its role is to give generic/driver code a stable way to test KVM guest features without knowing arch storage details.

Dependency is almost entirely on arch hooks (`kvm_arch_para_features()`, `kvm_arch_para_hints()`). Study note: behavior is only as complete as the architecture implementation; this file itself contains no fallback logic.

## `sources/bpf-next/include/linux/kvm_types.h`
Provides shared KVM scalar/address typedefs (`gpa_t`, `gfn_t`, `hpa_t`, `kvm_pfn_t`), export macros for KVM submodules, guest address caches (`gfn_to_hva_cache`, `gfn_to_pfn_cache`), optional MMU preallocation cache, and generic VM/vCPU stats payload structs. It depends on `<asm/kvm_types.h>` for arch extensions and kernel lock types.

This is the low-level type substrate consumed by `kvm_host.h` and implementations. Risk/study points: `gfn_to_pfn_cache` has explicit validity/locking fields that interact with MMU invalidation, and the export macros change symbol visibility depending on `CONFIG_KVM`/`KVM_SUB_MODULES`, which matters for modular builds.

## `sources/bpf-next/include/linux/l2tp.h`
Minimal wrapper for L2TP-over-IP support, just including IPv4/IPv6 socket headers and the UAPI L2TP definitions. Its integration role is to provide a kernel-internal include path for L2TPv3 users without redefining protocol ABI.

There is no logic here; study should move to the UAPI header or implementation files.

## `sources/bpf-next/include/linux/lantiq.h`
Configuration shim for Lantiq SoCs. Under `CONFIG_LANTIQ` it includes real SoC definitions; otherwise it provides harmless fallbacks like `LTQ_EARLY_ASC`, `CPHYSADDR(a)`, and `clk_get_fpi()` returning `NULL`.

Its role is to let generic code compile across Lantiq and non-Lantiq builds. Risk is that these dummy fallbacks can mask accidental use on unsupported platforms if callers do not validate `NULL`/zero results.

## `sources/bpf-next/include/linux/lapb.h`
Public kernel LAPB interface: error/status constants, mode flags (`STANDARD/EXTENDED`, `SLP/MLP`, `DTE/DCE`), callback registration struct, runtime parameter struct, and the exported control/data entry points (`lapb_register`, `lapb_connect_request`, `lapb_data_received`, etc.). It depends on `sk_buff`, timers, and `net_device`.

Integration role is the contract between network drivers/protocol users and the LAPB core. Risks are callback contract mismatches and state/timer configuration errors in `lapb_parms_struct`; this header alone shows that LAPB is callback-driven and per-net-device.

## `sources/bpf-next/include/linux/latencytop.h`
Conditional interface for scheduler latency accounting used by LatencyTop. When `CONFIG_LATENCYTOP` is enabled it defines `struct latency_record`, globals like `latencytop_enabled`, and inline gating for `account_scheduler_latency()`; otherwise it compiles to no-ops.

Its integration role is low-overhead optional instrumentation from scheduler/task code. Risk is mostly config blindness: callers may assume accounting exists, but the disabled build erases behavior entirely.

## `sources/bpf-next/include/linux/lcd.h`
Defines the LCD class abstraction: power constants, `struct lcd_ops`, `struct lcd_device`, optional platform hooks, and registration/unregistration APIs. Locking rules are documented inline: `ops_lock` protects `ops`, `update_lock` serializes `set_power()`, and drivers usually self-manage any extra locking for getters.

This sits alongside backlight/display class code and standardizes driver/user interaction via `struct device`. Risk/study points are the concurrency contract around driver unload (`ops == NULL`) and the deprecated intermediate power states, which new code should avoid.

## `sources/bpf-next/include/linux/lcm.h`
Declares pure math helpers `lcm()` and `lcm_not_zero()` with `__attribute_const__`. It is a tiny utility header with no state or policy.

Integration role is shared arithmetic support; any overflow or zero-handling semantics live in implementation, not here.

## `sources/bpf-next/include/linux/leafops.h`
Introduces a software-defined “leaf entry” abstraction over non-present PTE/PMD encodings such as swap, migration, device-private, hwpoison, and marker entries. Key APIs convert between page table entries and `softleaf_t`, classify entry types, extract PFNs/markers, and provide PMD helpers for THP migration/device-private cases.

Dependencies are MM internals (`mm_types.h`, `swapops.h`, `swap.h`) plus many config gates (`CONFIG_MIGRATION`, `CONFIG_DEVICE_PRIVATE`, `CONFIG_MEMORY_FAILURE`, `CONFIG_ARCH_ENABLE_THP_MIGRATION`). The integration role is to centralize page-table leaf metadata decoding so MM code does not open-code swap-entry bit interpretation; risks are arch/config-specific semantics, temporary reliance on `swp_entry_t` encoding, and the migration-sync ordering requirements around folio split/lock state.

## `sources/bpf-next/include/linux/led-class-flash.h`
Defines the flash LED class on top of the generic LED class: fault bit definitions, `struct led_flash_ops`, per-setting range/value container `struct led_flash_setting`, `struct led_classdev_flash`, registration APIs, and helpers for strobe/brightness/timeout/duration. It depends directly on `linux/leds.h`.

Integration role is the kernel-facing API for camera flash/torch drivers and V4L2-aligned fault reporting. Risks are incomplete op tables (`strobe_get` optional, others effectively required by helpers) and keeping fault bits synchronized with V4L2, as the comment explicitly requires.

## `sources/bpf-next/include/linux/led-class-multicolor.h`
Adds multicolor LED support via `struct mc_subled` and `struct led_classdev_mc`, plus registration APIs and `led_mc_calc_color_components()`. It depends on the generic LED class and DT color bindings.

Its role is to represent one logical LED composed of multiple color channels while reusing LED core naming/registration. Study note: per-channel intensity bookkeeping lives in `subled_info`; callers must keep `num_colors` consistent with allocated channel data.

## `sources/bpf-next/include/linux/led-lm3530.h`
Platform-data header for the LM3530 backlight/LED driver. It enumerates current limits, ALS averaging times, brightness ramp timings, ALS resistor selections, operation modes (`MANUAL/ALS/PWM`), ALS input source modes, PWM callbacks, and `struct lm3530_platform_data`.

This is legacy board-data configuration rather than a generic class API. Risk is mostly misconfigured magic values: many fields are raw register encodings and only `PWM` mode should use `pwm_data`.

## `sources/bpf-next/include/linux/leds-bd2802.h`
Very small platform-data header for the BD2802 RGB LED driver. It defines `struct bd2802_led_platform_data` with `rgb_time` and the `RGB_TIME(slopedown, slopeup, waveform)` bit-packing macro.

Integration role is board configuration for that driver. Study note: `RGB_TIME` directly encodes register fields, so callers must supply already-range-checked values.

## `sources/bpf-next/include/linux/leds-expresswire.h`
Shared protocol abstraction for Kinetic ExpressWire LED controllers. It defines timing parameters, common GPIO-backed properties, and three protocol operations: `expresswire_power_off()`, `expresswire_enable()`, and `expresswire_write_u8()`.

This is binary/protocol-relevant because timings are part of the wire encoding. Risks are hardware sensitivity to the `expresswire_timing` values and GPIO ownership/lifetime, since the protocol is implemented by precise GPIO pulsing.

## `sources/bpf-next/include/linux/leds-lp3944.h`
Platform-data header for the LP3944 LED controller. It provides LED index constants, status/type enums, per-LED config (`struct lp3944_led`), and a `struct lp3944_platform_data` holding up to eight LED definitions.

Its role is old-style static configuration for the controller driver. Risk is configuration mismatch between `leds_size` and populated array entries, and semantic differences between `LED` and `LED_INVERTED` types.

## `sources/bpf-next/include/linux/leds-lp3952.h`
Defines register addresses, bit flags, timing/current enums, channel IDs, and core structs for the TI LP3952 RGB controller. `struct ptrn_gen_cmd` is especially ABI/protocol-relevant: a packed bitfield/byte union encoding pattern-generator commands as two bytes.

Integration-wise this is the internal contract for the LP3952 driver around regmap/I2C, enable GPIO, and per-channel `led_classdev`s. Risks are packed bitfield portability/endianness assumptions in `ptrn_gen_cmd` and manual register programming via many raw constants.

## `sources/bpf-next/include/linux/leds-pca9532.h`
Declares state enum and platform structs for PCA9532 LEDs, including per-LED runtime object `struct pca9532_led` with embedded `led_classdev` and work item, plus controller-wide PWM/PSC defaults and optional GPIO base. It depends on LED core, workqueues, I2C client presence, and DT bindings.

Integration role is board/controller configuration plus per-LED bookkeeping for the PCA9532 driver. Risk: `PCA9532_KEEP` is a special sentinel, not a hardware state, so callers must not treat it like the other enum values.

## `sources/bpf-next/include/linux/leds-regulator.h`
Simple platform-data header for regulator-driven LEDs. `struct led_regulator_platform_data` carries the LED class name and initial brightness, and the comment documents the expected consumer supply naming (`vled`) and device naming conventions.

Its role is to bind a regulator consumer to the LED class driver. There is no logic here; risk is naming/config mismatch between regulator consumer definitions and the platform device instance.

## `sources/bpf-next/include/linux/leds-ti-lmu-common.h`
Common helper API for TI LMU LED drivers. It defines brightness register layout helpers (`LMU_11BIT_*`, max brightness constants), `struct ti_lmu_bank`, and shared helpers for brightness, ramp programming, and firmware-node parsing of ramp/brightness resolution.

Dependencies are regmap, delay/device/fwnode APIs, and LED/UAPI headers. Integration role is code-sharing across TI LMU drivers; risks are misprogramming split 11-bit brightness across LSB/MSB registers and inconsistent DT/fwnode properties across consumers.

## `sources/bpf-next/include/linux/leds.h`
This is the main LED subsystem header: core enums and naming data, the full `struct led_classdev`, class registration APIs, brightness/blink/pattern/sysfs helpers, trigger APIs (`struct led_trigger` and trigger registration/event functions), and generic platform data for GPIO LEDs and lookup tables. It depends on device model, locking primitives, timers/workqueues, DT LED bindings, and optional trigger/hw-changed configs.

Integration role is foundational across virtually all LED drivers and triggers. Risks/study points are the split between atomic `brightness_set` and sleepable `brightness_set_blocking`, the layered software/hardware blink behavior, feature flags packed into `flags/work_flags`, and large `#ifdef CONFIG_LEDS_TRIGGERS` behavior changes that replace trigger support with stubbed no-ops.

## `sources/bpf-next/include/linux/libata.h`
Massive top-level libata contract header covering quirks, flags, timeouts, ATA/SATA link and power-management policies, core data structures (`ata_host`, `ata_port`, `ata_link`, `ata_device`, `ata_queued_cmd`, `ata_port_operations`), helper macros/iterators, and declarations for core/SATA/SFF/BMDMA/ACPI/EH/PCI support. It depends on ATA protocol headers, SCSI host integration, DMA/scatterlist, ACPI, async work, and many config-specific transport layers.

Integration role is the central abstraction boundary between libata core and low-level ATA controller drivers: low-level drivers populate `ata_port_operations`, libata drives error handling, command issuance, transport policy, and SCSI translation. Risk is high due to dense flag/state machines (`pflags`, EH actions, QC flags), config-dependent API surfaces, and many protocol-specific invariants; study the core structs plus iteration/helpers (`ata_for_each_link/dev`, `ata_qc_from_tag`, power-management/quirk flags) before implementations.

## `sources/bpf-next/include/linux/libfdt.h`
Kernel wrapper that exposes the bundled device-tree compiler `libfdt` API through kernel-local environment definitions. It just includes `linux/libfdt_env.h` and then `scripts/dtc/libfdt/libfdt.h`.

Its integration role is to let in-kernel code reuse libfdt with kernel endian/types. Real semantics live in upstream `libfdt.h`, not here.

## `sources/bpf-next/include/linux/libfdt_env.h`
Defines the kernel environment expected by libfdt: integer limits/macros, big-endian typedefs (`fdt16_t`, `fdt32_t`, `fdt64_t`), and endian conversion helpers. It depends on kernel limits/string headers and `<asm/byteorder.h>`.

This is ABI-relevant because it fixes the data representation used by libfdt inside the kernel. Risk is mostly type/endian correctness; the conversions are straightforward wrappers over kernel byteorder helpers.

## `sources/bpf-next/include/linux/libgcc.h`
Declares compiler runtime helpers used by the kernel (`__ashldi3`, `__muldi3`, `__cmpdi2`, etc.) and defines endian-sensitive `DWstruct`/`DWunion` layouts used by those routines. It optionally includes arch-specific overrides from `<asm/libgcc.h>`.

Integration role is fallback arithmetic/compiler-support ABI between generated code and kernel-provided libgcc-like routines. Risk is binary-layout sensitivity: the `DWstruct` field order depends on endianness, so callers/implementations must agree exactly.

## `sources/bpf-next/include/linux/libnvdimm.h`
Public kernel header for the libnvdimm subsystem. It defines bad-range tracking, bus/region/command descriptors, interleave-set metadata, security and firmware activation ops, region flags, helper APIs for registering buses/DIMMs/regions, issuing ND commands, flush/persistency helpers, and pmem cache-flush abstractions.

Dependencies span I/O mapping, resources, UUIDs, device model, and optional arch pmem APIs. Integration role is the core contract between platform NVDIMM providers and generic namespace/region management; risks are broad but visible here around security state transitions, persistency semantics (`ND_REGION_PERSIST_*`, `ARCH_MEMREMAP_PMEM`), and provider callbacks that must match command/region topology precisely.

## `sources/bpf-next/include/linux/libps2.h`
Defines the generic PS/2 command/receive helper layer. `struct ps2dev` holds serio linkage, command serialization/waiting state, response buffer, NAK byte, and pluggable pre-receive/main receive handlers; APIs cover command send/drain lifecycle and the shared interrupt handler.

Integration role is to let keyboard/mouse drivers reuse robust PS/2 transaction handling atop serio. Risk/study points are concurrent command execution (`cmd_mutex`), interrupt-vs-command state transitions via `flags/cmdcnt`, and correct use of `pre_receive_handler` to classify bytes as process/ignore/error.

## `sources/bpf-next/include/linux/license.h`
Single helper `license_is_gpl_compatible()` checking a hard-coded whitelist of module license strings. It depends only on `strcmp`.

Integration role is policy gating for module licensing checks. Risk is intentionally narrow matching: alternate spellings are not accepted unless explicitly listed.

## `sources/bpf-next/include/linux/limits.h`
Kernel numeric limits header layering UAPI limits, kernel types, and VDSO limits, then defining max/min constants for `size_t`, `phys_addr_t`, `resource_size_t`, and basic integer types. It is a core utility header with no runtime logic.

Study note: `U32_MIN` is explicitly `0`, while signed mins derive from max values; this is simple but widely foundational.

## `sources/bpf-next/include/linux/linear_range.h`
Declares a reusable selector-to-value range abstraction for drivers that map linear hardware register encodings to physical quantities. It defines `struct linear_range`, convenience macros, and helpers to count values, get values/selectors, and search across arrays of ranges.

Integration role is shared numeric translation logic, commonly for regulator/LED/PMIC drivers. Risk is callers misunderstanding the “within/low/high” selector search semantics; the header clearly separates exact-found vs nearest-within APIs.

## `sources/bpf-next/include/linux/linkage.h`
Core C/assembly linkage/annotation header. It defines `asmlinkage`, syscall aliasing helpers, page-aligned section annotations, and a large set of assembly symbol macros (`SYM_FUNC_START/END`, `SYM_CODE_*`, `SYM_DATA_*`, aliases, inner labels) that encode ELF type/linkage/alignment consistently across architectures.

This is binary-tooling relevant because objtool, assembler, linker scripts, and syscall weak aliases all depend on these annotations. Risks are mostly misuse: deprecated macros still exist, behavior differs under `__ASSEMBLY__`, and wrong symbol annotations can break stack validation/debug info or exported symbol metadata.

## `sources/bpf-next/include/linux/linkmode.h`
Thin wrapper around bitmap operations specialized for ethtool link mode masks. It provides zero/fill/copy/and/or/subset/intersection helpers, bit operations, and declarations for pause resolution/setters.

Integration role is ergonomic and type-consistent handling of `__ETHTOOL_LINK_MODE_MASK_NBITS` bitmaps across networking code. Risk is minimal; the main point is that all operations are dimensioned to the ethtool mask width.

## `sources/bpf-next/include/linux/linux_logo.h`
Declares boot logo types, `struct linux_logo`, and exported built-in logo objects plus `fb_find_logo()` and optional extra-logo append support. It depends on `linux/init.h`.

Integration role is framebuffer/boot splash support. ABI risk is low, but the logo struct layout is fixed and CLUT handling is type-specific (`LINUX_LOGO_CLUT224` only uses `clut/clutsize`).
