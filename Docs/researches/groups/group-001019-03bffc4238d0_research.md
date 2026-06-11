## `sources/bpf-next/drivers/acpi/acpi_video.c`
- Purpose: ACPI video bus driver for firmware-managed display outputs, backlight control, brightness hotkeys, EDID retrieval, and thermal cooling registration.
- Important symbols/config: module params `brightness_switch_enabled`, `allow_duplicates`, `report_key_events`, `hw_changes_brightness`, `device_id_scheme`, `only_lcd`; core structs `acpi_video_bus`, `acpi_video_device`, `acpi_video_device_attrib`; auxiliary driver `acpi_video_bus`; DMI quirk table `video_dmi_table`.
- Dependencies: ACPI methods `_DOS`, `_DOD`, `_ADR`, `_BCL`, `_BCM`, `_BQC`/`_BCQ`, `_DDC`; Linux backlight, input, thermal, PM notifier, PCI, DMI, auxiliary bus, notifier chain APIs.
- Integration role: probes ACPI companion devices on auxiliary bus, enumerates output devices, binds `_DOD` entries to child ACPI devices, optionally registers `/sys/class/backlight` devices, installs ACPI notify handlers, exports `acpi_video_register*`, `acpi_video_get_levels`, `acpi_video_get_edid`, and brightness-key ownership helpers for other drivers.
- Risks: firmware is heavily quirk-driven; `_BQC` may be invalid or index-based, so code mutates capabilities at runtime and falls back to cached brightness; duplicate ACPI video buses are possible; global state (`video_bus_head`, `may_report_brightness_keys`, `register_count`) means ordering/locking matters; `acpi_video_dev_register_backlight()` returns early if cooling-device registration fails, leaving partial backlight-only setup.
- Study notes: follow `acpi_video_bus_probe()` first, then `_DOD` enumeration, `_BCL` parsing in `acpi_video_get_levels()`, brightness event flow via delayed work, and DMI callbacks that rewrite behavior before registration.

## `sources/bpf-next/drivers/acpi/acpi_watchdog.c`
- Purpose: ACPI WDAT table discovery and platform-device creation for ACPI-backed watchdogs.
- Important symbols/config: `acpi_watchdog_get_wdat()`, `acpi_has_watchdog()`, `acpi_watchdog_init()`, boot param `acpi_no_watchdog`; RTC conflict filter `acpi_watchdog_uses_rtc()`.
- Dependencies: ACPI table APIs (`acpi_get_table`, `acpi_put_table`), WDAT schema structs, Linux resource-list helpers, `platform_device_register_simple()`, optional RTC macros under `CONFIG_RTC_MC146818_LIB`.
- Integration role: decides whether ACPI watchdog should win over native watchdog drivers, merges WDAT register regions into resource arrays, then instantiates `wdat_wdt`.
- Risks: skips any WDAT with non-memory/non-IO GAS spaces; silently ignores BIOS-disabled WDAT and legacy PCI WDT descriptions; resource merging depends on `resource_union()` behavior; no stored `pdev`, so failure after registration is only logged.
- Study notes: the key policy choice is “prefer ACPI watchdog only when WDAT exists, is enabled, non-PCI, and does not touch RTC SRAM.”

## `sources/bpf-next/drivers/acpi/acpica/Makefile`
- Purpose: build manifest for ACPICA core inside the kernel ACPI subsystem.
- Important symbols/config: `ccflags-y := -D_LINUX -DBUILDING_ACPICA`; debug flag `-DACPI_DEBUG_OUTPUT`; warning suppression for `tbfind.o`; umbrella object `obj-y += acpi.o`.
- Dependencies: object lists are grouped by ACPICA subsystems: dispatcher (`ds*`), events (`ev*`), executor/interpreter (`ex*`), hardware (`hw*`), namespace (`ns*`), parser (`ps*`), resources (`rs*`), tables (`tb*`), utilities (`ut*`), debugger (`db*`).
- Integration role: collapses many ACPICA translation units into `acpi.o`, and gates optional pieces with `CONFIG_PCI`, `CONFIG_ACPI_DEBUGGER`, and `ACPI_FUTURE_USAGE`.
- Risks: feature surface is compile-time sensitive; missing config symbols change available prototypes/behavior across headers; `ACPI_FUTURE_USAGE` is a nonstandard gate that may hide dormant code paths.
- Study notes: this file is the map for the header set below; object prefixes correspond closely to subsystem headers like `acdispat.h`, `acevents.h`, `acinterp.h`, `acnamesp.h`, and `acparser.h`.

## `sources/bpf-next/drivers/acpi/acpica/acapps.h`
- Purpose: common application/tooling header for ACPICA userland-style utilities.
- Important symbols/config: branding/sign-on macros `ACPI_COMMON_SIGNON`, `ACPI_COMMON_HEADER`, `ACPI_COMMON_BUILD_TIME`; usage-print helpers; file suffix constants; getopt globals and file/table helper prototypes.
- Dependencies: standard headers only when `ACPI_USE_STANDARD_HEADERS`; ACPICA core types like `acpi_status`, `ACPI_FILE`, `struct acpi_table_header`, `struct acpi_new_table_desc`.
- Integration role: defines small front-end conventions shared by ACPICA tools such as disassemblers/table utilities, especially file loading, path splitting, and CLI option parsing.
- Risks: macro-heavy printing APIs assume stdio side effects; dual use in kernel-derived and application builds means header consumers must supply compatible types/macros.
- Study notes: this is not kernel-driver logic; it is scaffolding for ACPICA tools around table ingestion and filename generation.

## `sources/bpf-next/drivers/acpi/acpica/accommon.h`
- Purpose: canonical “include everything internal” header for ACPICA sources.
- Important symbols/config: ordered includes of `acconfig.h`, `acmacros.h`, `aclocal.h`, `acobject.h`, `acstruct.h`, `acglobal.h`, `achware.h`, `acutils.h`, and optionally `acclib.h`.
- Dependencies: almost every internal ACPICA type and global comes transitively from here.
- Integration role: normalizes internal compile environment and enforces include ordering, which matters because later headers depend on types/macros from earlier ones.
- Risks: broad transitive inclusion increases coupling; changing include order can break opaque type assumptions across the subsystem.
- Study notes: treat this as the root internal header; the rest of the ACPICA headers in this manifest are pieces of the API surface it aggregates.

## `sources/bpf-next/drivers/acpi/acpica/acconvert.h`
- Purpose: comment-conversion and ASL/AML round-trip support declarations for the ASL compiler/disassembler path.
- Important symbols/config: comment-state constants (`ASL_COMMENT_*`, `AML_COMMENT_*`); converter/disassembler functions like `cv_process_comment()`, `cv_capture_comments()`, `cg_write_aml_comment()`, `cv_switch_files()`.
- Dependencies: only active under `ACPI_ASL_COMPILER`; uses parse objects, parse state, comment/file node structs defined elsewhere.
- Integration role: preserves and reattaches comments while converting between source-like ASL forms and parsed AML/disassembly structures.
- Risks: comment placement is stateful and parse-tree attached, so ordering bugs can silently distort regenerated ASL rather than failing loudly.
- Study notes: this header is paired with the converter-only members added to `union acpi_parse_object` in `aclocal.h`.

## `sources/bpf-next/drivers/acpi/acpica/acdebug.h`
- Purpose: debugger/disassembler interface declarations for ACPICA’s AML debugger.
- Important symbols/config: command metadata structs (`acpi_db_command_info`, `acpi_db_command_help`, `acpi_db_argument_info`), execution flags (`EX_*`), and large surface of `acpi_db_*` entry points for commands, object display, execution, history, and I/O.
- Dependencies: optionally includes `acdisasm.h` under `ACPI_DISASSEMBLER`; conditional return macros like `ACPI_DBR_DEPENDENT_RETURN_OK`.
- Integration role: exposes debugger front-end commands and helper routines that operate on namespace nodes, parse objects, walk states, and internal operand objects.
- Risks: large API surface tied to many internal types; behavior is highly compile-flag dependent (`ACPI_DEBUGGER`, `ACPI_DISASSEMBLER`, allocation tracking).
- Study notes: group functions by filename prefixes in comments (`dbcmds`, `dbconvert`, `dbmethod`, `dbnames`, etc.); they map directly onto source modules listed in the Makefile.

## `sources/bpf-next/drivers/acpi/acpica/acdispat.h`
- Purpose: dispatcher interface between ACPICA parser, namespace loader, and interpreter.
- Important symbols/config: prototypes grouped by subsystem prefixes `dsargs`, `dscontrol`, `dsopcode`, `dsexec`, `dsfield`, `dsload`, `dsmthdat`, `dsmethod`, `dsinit`, `dsobject`, `dspkginit`, `dsutils`, `dswscope`, `dswstate`, `dsdebug`; local/arg pseudo-name constants `NAMEOF_LOCAL_NTE`, `NAMEOF_ARG_NTE`.
- Dependencies: relies on `acpi_walk_state`, parse objects, namespace nodes, operand objects, owner IDs, and generic state from other internal headers.
- Integration role: describes the core runtime pipeline: load AML into namespace, create internal objects, execute control methods, manage operand/result/scope stacks.
- Risks: nearly every interface mutates shared walk-state/namespace state; misuse typically causes interpreter corruption rather than isolated failure.
- Study notes: this header is the best map of execution phases in ACPICA; correlate function prefixes with the Makefile object groups to navigate implementation.

## `sources/bpf-next/drivers/acpi/acpica/acevents.h`
- Purpose: declarations for ACPICA fixed events, GPEs, SCI handling, global lock, notify queueing, and op-region handler plumbing.
- Important symbols/config: `ACPI_GPE_IS_POLLING_NEEDED()` macro gated by `ACPI_USE_GPE_POLLING`; event/GPE APIs `acpi_ev_*`; hardware-dependent stubs gated with `ACPI_HW_DEPENDENT_RETURN_*`.
- Dependencies: namespace nodes, GPE/event structs from `aclocal.h`, region/address-space types, owner IDs.
- Integration role: central contract for event initialization, GPE block creation, handler installation, region attach/detach, SCI dispatch, and `_REG` execution.
- Risks: compile-time hardware reduction changes available behavior; GPE state machines depend on small flag fields and runtime counts, which are easy to mis-handle.
- Study notes: separate it mentally into four areas: fixed events, GPE lifecycle, address-space handlers, and SCI/global-lock management.

## `sources/bpf-next/drivers/acpi/acpica/acglobal.h`
- Purpose: declarations and initializers for ACPICA global variables.
- Important symbols/config: root table globals, integer-width globals, mutex/spinlock globals, caches, global handlers, owner-ID allocator state, namespace roots, debugger/disassembler flags, event/GPE globals, application-only globals.
- Dependencies: macros `ACPI_GLOBAL` and `ACPI_INIT_GLOBAL` determine storage/initialization model; many types come from `aclocal.h` and related headers.
- Integration role: this is the shared state backbone for ACPICA; nearly every subsystem reads or mutates some portion of it.
- Risks: very high coupling and heavy compile-time variability; many globals exist only under certain feature flags, so call sites must align with config; concurrency correctness depends on the separate lock globals being used consistently.
- Study notes: the section comments are useful boundaries: tables, locking, miscellaneous, namespace, interpreter/parser, hardware, events, debugger/disassembler, application support.

## `sources/bpf-next/drivers/acpi/acpica/achware.h`
- Purpose: hardware-facing ACPICA interfaces for ACPI registers, sleep/wake, GPE hardware, port I/O validation, and optional PCI config support.
- Important symbols/config: `_SST` state constants; `acpi_hw_*` APIs for register read/write, PM1 control, status clearing, legacy/extended sleep, GPE manipulation, and optional `acpi_hw_derive_pci_id()`.
- Dependencies: ACPI GAS/register structs, GPE structs, event-status types, PCI gating via `ACPI_PCI_CONFIGURED`.
- Integration role: abstracts the raw hardware/register layer beneath higher event and interpreter code.
- Risks: compile-time stub for `acpi_hw_derive_pci_id()` returns `AE_SUPPORT`; callers must tolerate reduced functionality; interfaces operate on raw addresses/bit widths, so validation paths are security/stability critical.
- Study notes: pair this with `acevents.h` and the register/mask definitions in `aclocal.h` for the full hardware story.

## `sources/bpf-next/drivers/acpi/acpica/acinterp.h`
- Purpose: interpreter/executor interface declarations for AML object conversion, field I/O, method creation/execution helpers, stores, mutexes, debug tracing, and default region handlers.
- Important symbols/config: operand dump metadata (`acpi_exdump_info`, `ACPI_EXD_*`), conversion APIs `acpi_ex_convert_*`, execution families `acpi_ex_opcode_*`, store/resolve helpers, region handlers for system memory, I/O, PCI, CMOS, EC, SMBus, data tables.
- Dependencies: walk state, parse objects, operand objects, namespace nodes, thread state, trace enums, region types.
- Integration role: defines the runtime semantics layer that the dispatcher calls once AML has been parsed and operands resolved.
- Risks: object/type coercion and field-access routines are subtle and central; wrong implicit conversion or region access rules would affect many AML operations.
- Study notes: the `ex*` prefix taxonomy mirrors executor submodules in the Makefile; `exoparg*` groupings correspond to opcode arity.

## `sources/bpf-next/drivers/acpi/acpica/aclocal.h`
- Purpose: core internal ACPICA data-type definitions shared across subsystems.
- Important symbols/config: mutex/lock IDs, namespace node structure, table-list descriptors, predefined-name/package metadata, GPE/event structs, generic state union, parser structures (`acpi_parse_state`, `union acpi_parse_object`), debug/allocation structs, external/disassembler structs.
- Dependencies: foundational ACPICA scalar types/macros from earlier headers; many later headers only declare functions against these structs.
- Integration role: this is the main schema file for ACPICA internals; it defines the shapes of namespace, parser, event, and execution state.
- Risks: many structures are memory-layout sensitive; some fields exist only under feature macros, so ABI/layout differs by build; shared `descriptor_type` placement is a hard invariant across namespace/object/descriptor unions.
- Study notes: pay special attention to `struct acpi_namespace_node`, GPE structs, `union acpi_generic_state`, and `union acpi_parse_object`; most other headers are APIs over these types.

## `sources/bpf-next/drivers/acpi/acpica/acmacros.h`
- Purpose: subsystem-wide macro utilities for casting, endian-safe moves, rounding, bit operations, error-reporting wrappers, opcode-table entry construction, and ASL converter shims.
- Important symbols/config: `ACPI_MOVE_*` families with endian/misalignment variants; power-of-two and bitmask helpers; `ACPI_ERROR_*` wrappers; opcode constructors `ACPI_OP`, `ARG_*`, `ARGI_LIST*`, `ARGP_LIST*`; ASL converter adapter macros under `ACPI_ASL_COMPILER`.
- Dependencies: many macros depend on compile-time endianness, alignment, and feature flags such as `ACPI_BIG_ENDIAN`, `ACPI_MISALIGNMENT_NOT_SUPPORTED`, `ACPI_NO_ERROR_MESSAGES`.
- Integration role: provides the low-level macro vocabulary used throughout ACPICA sources and tables.
- Risks: layout/cast/unaligned access macros are correctness-critical and architecture-sensitive; several macros evaluate arguments multiple times, so callers must avoid side effects.
- Study notes: `ACPI_MOVE_*` and opcode argument-packing macros are especially important for understanding table parsing and AML opcode metadata.

## `sources/bpf-next/drivers/acpi/acpica/acnamesp.h`
- Purpose: namespace subsystem API for loading, walking, lookup, object attachment, predefined-name validation/repair, dumping, and pathname conversion.
- Important symbols/config: lookup/walk flags (`ACPI_NS_*`), package-element sentinels, and broad `acpi_ns_*` prototype surface covering load, parse, lookup, conversion, evaluation, repair, and teardown.
- Dependencies: namespace nodes, walk state, operand objects, predefined info structs, evaluate info, callback types.
- Integration role: mediates between parsed AML names and runtime objects, including both initial namespace creation and later dynamic evaluation/repair.
- Risks: namespace lookup flags materially change semantics; object-repair routines can mask firmware defects by converting return values, which is good for compatibility but complicates reasoning.
- Study notes: follow the subsystem comments: init/load, walk/access, eval, predefined validation, repair, search, utils.

## `sources/bpf-next/drivers/acpi/acpica/acobject.h`
- Purpose: definition of `union acpi_operand_object`, ACPICA’s central runtime object representation.
- Important symbols/config: common header layout `ACPI_OBJECT_COMMON_HEADER`; concrete object structs for integers, strings, buffers, packages, methods, mutexes, regions, devices, processors, thermal zones, fields, handlers, references, extra/data/cache objects; descriptor-type enum and `union acpi_descriptor`.
- Dependencies: namespace nodes, handler callback types, thread state, internal method typedef, region/GPE-related types.
- Integration role: all AML runtime values and many internal handlers are carried through this union; it is the interpreter’s core data model.
- Risks: explicit packing/alignment choices are critical; common-field placement must match namespace-node expectations; reference counting and flag bits drive lifetime and state validity across many code paths.
- Study notes: understand the common header, then the major families: simple data, executable objects, notification-capable objects, field objects, handlers, references, and extra metadata.

## `sources/bpf-next/drivers/acpi/acpica/acopcode.h`
- Purpose: AML opcode metadata tables expressed as preprocessor macros for parse-time and runtime argument signatures.
- Important symbols/config: opcode bounds (`MAX_EXTENDED_OPCODE`, `_UNK`, `_ASC`, `_NAM`, `_PFX`); `ARGP_*` macros for parser arguments and `ARGI_*` macros for interpreter/runtime operand requirements.
- Dependencies: the argument-packing helpers come from `acmacros.h`; actual opcode table population happens elsewhere (`psopcode.c` per comments).
- Integration role: acts as declarative schema for AML instruction decoding, letting parser and interpreter share consistent argument descriptions.
- Risks: this data is effectively executable spec; any mismatch between `ARGP_*` and `ARGI_*` signatures or real opcode semantics breaks parsing or execution broadly.
- Study notes: compare parse vs runtime forms for the same opcode to see where name resolution, target handling, and type coercion happen.

## `sources/bpf-next/drivers/acpi/acpica/acparser.h`
- Purpose: parser subsystem interface for AML parsing, parse tree creation/walking, scope management, and opcode/name extraction.
- Important symbols/config: parse-mode flags (`ACPI_PARSE_*`), exposed opcode index tables, and `acpi_ps_*` APIs grouped by module (`psxface`, `psargs`, `psfind`, `psobject`, `psopinfo`, `psparse`, `psloop`, `psscope`, `pstree`, `pswalk`, `psutils`, `psdump`).
- Dependencies: evaluate info, parse state, walk state, parse objects, namespace nodes, operand objects, owner IDs.
- Integration role: converts AML byte streams into parse objects and drives callback-based walks used by namespace loading and method execution.
- Risks: parser behavior changes with flags such as load pass 1/2, execute, disassemble, deferred op, and module-level parsing; tree deletion ownership must match caller expectations.
- Study notes: start with `acpi_ps_parse_aml()`, then scope helpers, then tree walkers; the header shows the parser’s full lifecycle from raw AML bytes to walked parse trees.
