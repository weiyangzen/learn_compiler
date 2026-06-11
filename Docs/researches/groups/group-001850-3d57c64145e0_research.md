## `sources/bpf-next/drivers/gpu/nova-core/gsp/fw/commands.rs`
Hand-written wrappers around generated GSP firmware payload structs. `GspSetSystemInfo::init` fills `bindings::GspSystemInfo` from PCI BARs/IDs plus hard-coded VA and PCI-mirror values, while `PackedRegistryEntry`, `PackedRegistryTable`, and `GspStaticConfigInfo` expose the small command/message payloads the rest of the driver uses.

Dependencies are the Rust kernel PCI/device/init/transmute APIs plus `super::bindings`; integration-wise this is the typed boundary between Nova code and the firmware ABI. Main risks are the hard-coded constants, only supporting DWORD registry entries, and the explicit unsafe `AsBytes`/`FromBytes` impls that knowingly ignore padding rules because these objects stay kernel-internal.

## `sources/bpf-next/drivers/gpu/nova-core/gsp/fw/r570_144.rs`
Version-scoped firmware binding module: it imports the generated `r570_144/bindings.rs`, suppresses bindgen-style lint noise, and adds one `Zeroable` impl for `__IncompleteArrayField<T>`. This file’s job is naming and containment, not logic.

Its dependencies are `kernel::ffi`, `pin_init::MaybeZeroable`, and the included generated file. The integration risk is pure ABI drift: every consumer of this module is implicitly tied to the specific firmware layout/version encoded here.

## `sources/bpf-next/drivers/gpu/nova-core/gsp/fw/r570_144/bindings.rs`
Large bindgen-generated firmware ABI surface. Visible content includes protocol constants, message function/event IDs, `GspSystemInfo`, `GspStaticConfigInfo_t`, WPR metadata, registry table structs, message queue structs, RPC headers, and sequencer command/payload layouts.

It integrates as the raw on-wire/in-memory contract used by `commands.rs`, the command queue, and the sequencer. Main risks are typical generated-ABI hazards: unions, flexible-array stand-ins, explicit padding, zero-init defaults for complex structs, and the need for higher layers to perform all bounds/version validation before interpreting raw bytes.

## `sources/bpf-next/drivers/gpu/nova-core/gsp/sequencer.rs`
Implements the pre-Hopper GSP CPU sequencer execution path. It receives a `RunCpuSequencer` message from `Cmdq`, parses variable-length commands from an `SBufferIter`-backed buffer into `GspSeqCmd`, and executes MMIO writes/polls/delays plus GSP/SEC2 falcon control operations.

Key symbols are `GspSequence`, `GspSeqCmd`, `GspSequencer`, `GspSeqIter`, and `GspSequencerParams`; dependencies are `Bar0`, `Falcon<Gsp>`, `Falcon<Sec2>`, `fw::*` payload accessors, and kernel poll/sleep/time helpers. Risks: parse failures in the iterator are logged and then stop iteration rather than surfacing directly, `RegStore` currently throws away the read value, error logging uses `seq_info.cmd_index` rather than a live execution index, and `CoreResume` is a tightly ordered boot-critical path.

## `sources/bpf-next/drivers/gpu/nova-core/nova_core.rs`
Crate root and module entry for the Nova Core GPU driver. It wires submodules, registers the PCI adapter in `NovaCoreModule::init`, creates a global debugfs root, and relies on `DebugfsRootGuard` plus field drop order to clear that global on teardown.

Important symbols are `DEBUGFS_ROOT`, `NovaCoreModule`, `module!`, and `kernel::module_firmware!`. The main visible risk is the `static mut` global debugfs state: safety depends on the stated init/drop ordering and on no conflicting concurrent access outside those assumptions.

## `sources/bpf-next/drivers/gpu/nova-core/num.rs`
Utility layer for lossless numeric casts and bounded enums. It provides `impl_safe_as!`, `impl_const_into!`, `FromSafeCast`, `IntoSafeCast`, and the `bounded_enum!` macro so Nova code can avoid raw `as` casts where truncation would be easy to miss.

Dependencies are kernel build/static asserts and architecture config gates. Integration role is low-level infrastructure used by register and sequencer code; the main study point is that only explicitly enumerated conversions exist, so missing impl coverage is intentional rather than automatic.

## `sources/bpf-next/drivers/gpu/nova-core/regs.rs`
Typed MMIO register descriptions for Nova GPU bring-up. The file defines register blocks for PMC/PBUS/PFB/PGSP/PGC6/PDISP/FUSE/PFALCON/PFALCON2/PRISCV and adds helper methods such as framebuffer size calculation, WPR bound decoding, VGA workspace extraction, falcon reset, and chipset derivation.

Dependencies are the kernel `register!` machinery, `Bar0`, falcon/gpu enums, and numeric cast helpers. Integration-wise this is the ABI layer the falcon/GSP boot code reads and writes; main risks are chip-specific register differences, fallible bitfield-to-enum conversions, and comments that some array sizes/offset assumptions are conservative because hardware docs are incomplete.

## `sources/bpf-next/drivers/gpu/nova-core/sbuffer.rs`
Small abstraction for treating multiple discontiguous byte slices as one read/write stream. `SBufferIter` supports `new_reader`, `new_writer`, `read_exact`, `write_all`, `flush_into_kvec`, and iterator-style byte reads.

It integrates with GSP queue/message code to avoid requiring contiguous buffers up front. Risks are modest but real: it encodes short-read/short-write as `EINVAL`/`ETOOSMALL`, assumes non-empty slices after filtering, and `flush_into_kvec` eagerly copies all remaining data.

## `sources/bpf-next/drivers/gpu/nova-core/vbios.rs`
VBIOS ROM scanner/parser that walks chained BIOS images out of BAR0, recognizes PCI-AT and FWSEC images, finds the BIT token that points at Falcon data, builds a PMU lookup table, and finally exposes the FWSEC ucode/signature payload through `FwSecBiosImage`. The top-level product is `Vbios { fwsec_image }`.

Important symbols are `VbiosIterator`, `BiosImage`, `PciRomHeader`, `PcirStruct`, `NpdeStruct`, `BitHeader`, `BitToken`, `PmuLookupTable`, `FwSecBiosBuilder`, and `FwSecBiosImage::{header,ucode,sigs}`. Risks are offset arithmetic and format assumptions across multiple image types, mandatory 4-byte ROM reads, and the bespoke correction for the BIT Falcon pointer’s assumption that PCI-AT and FWSEC images are contiguous in memory.

## `sources/bpf-next/drivers/gpu/tests/Makefile`
KUnit build glue for the GPU buddy tests. It builds `gpu_buddy_test.o` and `gpu_random.o` into `gpu_buddy_tests.o` under `CONFIG_GPU_BUDDY_KUNIT_TEST`.

Its integration role is purely configuration/build aggregation. The main study note is that the helper RNG object is compiled into the same test bundle, so test logic depends on that local utility API rather than generic kernel test helpers.

## `sources/bpf-next/drivers/gpu/tests/gpu_buddy_test.c`
Large KUnit suite exercising `gpu_buddy` allocation behavior across max-order, optimistic/pessimistic/pathological fragmentation, contiguous allocation, clear/dirty handling, exact-range allocation, bias/range constraints, and newer offset-alignment subtree tracking. The suite is registered through `gpu_buddy_test_suite`, with slow/perf coverage explicitly marked for the fragmentation timing case.

Dependencies are `linux/gpu_buddy.h`, list helpers, kernel randomness, and the local `gpu_random` helpers. Integration role is regression coverage; risks are that performance-oriented tests log timings but do not enforce thresholds, and randomized cases widen coverage but can make diagnosis depend on the emitted `random_seed`.

## `sources/bpf-next/drivers/gpu/tests/gpu_random.c`
Test utility implementation for bounded pseudo-random values and randomized order arrays. It exports `gpu_prandom_u32_max_state`, `gpu_random_reorder`, and `gpu_random_order`.

Dependencies are kernel random/slab/bitops APIs. Integration role is test-only support for buddy allocator stress cases; the notable study point is that reorder is repeated random swapping, not a documented Fisher-Yates shuffle.

## `sources/bpf-next/drivers/gpu/tests/gpu_random.h`
Header for the local GPU test RNG helpers. It exposes the seed-state macros `GPU_RND_STATE_INITIALIZER`/`GPU_RND_STATE` and the three helper function declarations.

The file explicitly says this is a temporary home for utility code that should move to `lib/`. Integration risk is minimal; it exists to keep the KUnit tests reproducible and self-contained.

## `sources/bpf-next/drivers/gpu/trace/Kconfig`
Adds `CONFIG_TRACE_GPU_MEM`, default `n`, for enabling GPU memory usage tracepoints. The help text frames it as profiling/Android-focused and notes that actual tracepoint availability varies by driver.

Integration-wise this gates the tracepoint object in `drivers/gpu/trace`. The visible risk is simply configuration mismatch: enabling the option does not guarantee every GPU driver emits meaningful events.

## `sources/bpf-next/drivers/gpu/trace/Makefile`
Build file for the GPU tracepoint unit. It compiles `trace_gpu_mem.o` when `CONFIG_TRACE_GPU_MEM` is enabled.

No further logic is present. This is a straight config-to-object hook.

## `sources/bpf-next/drivers/gpu/trace/trace_gpu_mem.c`
Tracepoint definition TU that instantiates the GPU memory trace events and exports the `gpu_mem_total` tracepoint symbol. The real event schema is external in `<trace/events/gpu_mem.h>`.

Integration role is linker/registration plumbing for the trace ABI. Risks and semantics are mostly outside this file because the event definitions themselves are not shown here.

## `sources/bpf-next/drivers/gpu/vga/Kconfig`
Defines `CONFIG_VGA_SWITCHEROO` for laptop hybrid-graphics switching support. It is tightly platform-gated (`X86`, `ACPI`, `PCI`, framebuffer console constraints) and selects `VGA_ARB`.

Its integration role is enabling the `vga_switcheroo` subsystem for muxed hybrid laptops. The study note is that the help text is user-facing and explicitly centered on older hybrid-graphics laptop designs.

## `sources/bpf-next/drivers/gpu/vga/Makefile`
Build glue for the VGA switcheroo subsystem. It produces `vga_switcheroo.o` under `CONFIG_VGA_SWITCHEROO`.

No special flags or split objects are visible. This is a simple one-object subsystem build hook.

## `sources/bpf-next/drivers/gpu/vga/vga_switcheroo.c`
Core hybrid-GPU switch/power subsystem for muxed and muxless laptops. It manages registered GPU/audio clients and one handler, exposes manual control through debugfs, handles delayed switching and DDC line switching, and augments runtime PM with handler-controlled power switching.

Key symbols are the global `vgasr_priv`, client/handler registration APIs, `vga_switchto_stage1/2`, the debugfs `switch` command parser, DDC lock/unlock helpers, and runtime-PM domain helpers. Risks are high statefulness and callback dependence: a single global instance, multiple locks, string-driven debugfs control, handler/client cooperation requirements, and different semantics for manual power control versus driver runtime PM.

## `sources/bpf-next/drivers/greybus/Kconfig`
Top-level Greybus configuration menu plus host-controller options. `GREYBUS` depends on `SYSFS`, `GREYBUS_BEAGLEPLAY` adds firmware loader/upload and serial-bus dependencies, and `GREYBUS_ES2` depends on USB.

Integration role is selecting the Greybus core and optional host drivers. The visible study note is that the Kconfig structure cleanly separates the protocol core from transport-specific host implementations.

## `sources/bpf-next/drivers/greybus/Makefile`
Object aggregation for the Greybus core and optional host drivers. `greybus-y` lists the core source files, `ccflags-y += -I$(src)` supports local trace includes, and config-gated modules `gb-beagleplay.o` and `gb-es2.o` are added separately.

Its integration role is the central build manifest for the subsystem. Risk is routine object/config drift if the source list and Kconfig fall out of sync.

## `sources/bpf-next/drivers/greybus/arpc.h`
Packed APBridgeA RPC protocol definitions. It provides result codes, generic request/response headers, request type constants, and specific payload structs for cport connected/quiesce/clear/flush/shutdown operations.

Integration role is binary ABI definition for Greybus-adjacent RPC traffic. Main risks are packed layout and endianness correctness: callers must serialize little-endian fields exactly and respect the header size semantics.

## `sources/bpf-next/drivers/greybus/bundle.c`
Greybus bundle device implementation. It adds bundle sysfs attributes (`bundle_class`, `bundle_id`, mutable `state`), defines `greybus_bundle_type`, constructs bundle devices with `gb_bundle_create/add/destroy`, and on PM uses either driver runtime callbacks or bulk connection enable/disable plus remote control-protocol suspend/resume.

Dependencies are the Linux device model, Greybus control/connection APIs, and trace hooks. Risks: `state_store` accepts arbitrary userspace strings into heap storage, PM behavior forks depending on whether the bound driver has runtime PM ops, and duplicate bundle IDs are only checked per interface at creation time.

## `sources/bpf-next/drivers/greybus/connection.c`
Transport/state-machine core for Greybus connections. It allocates host cports, creates static/control/bundle/offloaded connections, enables them through host driver + SVC + control protocol handshakes, routes inbound data, manages active operations with kref/locks/workqueue, and tears connections down through flush/quiesce/shutdown/clear flows.

Important symbols are `_gb_connection_create`, `gb_connection_enable`, `gb_connection_enable_tx`, `gb_connection_disable*`, `greybus_data_rcvd`, shutdown helpers, and the operation-cancellation paths. Risks are mostly concurrency and lifecycle complexity: global and per-connection locking, multiple connection classes with different behavior, and long error unwinds around state transitions like `DISABLED -> ENABLED_TX/ENABLED -> DISCONNECTING -> DISABLED`.

## `sources/bpf-next/drivers/greybus/control.c`
Greybus control-protocol client for one interface. It negotiates control protocol version, fetches bundle versions and manifests, sends connected/disconnected/disconnecting/mode-switch notifications, performs bundle/interface PM operations, and exposes control devices with vendor/product sysfs attributes.

Dependencies are Greybus connection and operation APIs plus protocol structs from headers not shown. Integration role is foundational: bundle PM and connection management above both call into this layer, and `gb_control_enable` is the capability gate that first brings up TX-only control connectivity and then records which optional control features are safe to use.
