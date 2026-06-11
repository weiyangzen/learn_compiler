## `sources/binutils-gdb/gprofng/src/Elf.cc`
- Purpose: concrete ELF/BFD reader for `gprofng`. It opens object files, caches headers/sections/symbol tables, resolves debug companions (`.gnu_debuglink`, `.gnu_debugaltlink`), handles Solaris `.SUNW_ancillary`, and exposes helpers used by DWARF/symbol consumers.
- Important symbols/configuration: `Elf::elf_init()` wraps global `bfd_init`; constructor sets `BFD_DECOMPRESS`, validates `bfd_object`, derives `elf_class`/`elf_datatype`, and scans sections for `.stab*`, `.__analyzer_info`, `.info`, `.plt`, and any `.debug*`. `debug_dirs[]` is compiled from `DEBUGDIR` and `EXTRA_DEBUG_ROOT*`.
- Dependencies: strong coupling to GNU BFD (`bfd.h`, `elf-bfd.h`, `elf/internal.h` APIs such as `elf_elfheader`, `bfd_canonicalize_symtab`, `bfd_follow_gnu_debuglink`), plus project types `Data_window`, `DbeMessages`, `DwrSec`, `DbeFile`, `DbeSession`, `Vector`, `StringBuilder`.
- Integration role: central binary-introspection layer. `get_dwr_section()` converts ELF section bytes into `DwrSec` for DWARF parsing; `elf_getsym()`/`get_funcname_in_plt()` expose symbol lookup; `find_ancillary_files()` and `find_gnu_debug_files()` extend lookup across related debug files.
- Risks: heavy manual ownership across `Elf_Data`, `DwrSec`, BFD symbol buffers, and nested `Elf` objects; `elf_getdata(sec)` indexes `data[sec]` before validating `sec < e_shnum`; `elf_getancillary()` walks raw entries without checking `d_size`; ancillary matching is checksum/name heuristic-driven and emits warnings but can silently skip mismatches; `get_baseAddr()` assumes exactly one RX `PT_LOAD`.
- Study notes: endian correction is delegated to `decode(...)` and `need_swap_endian`; compressed sections are materialized via BFD and tagged with local `SEC_DECOMPRESSED`; section dumping helpers at the end are diagnostic-only but useful for understanding what fields the rest of gprofng cares about.

## `sources/binutils-gdb/gprofng/src/Elf.h`
- Purpose: public interface and lightweight local ELF data definitions for the `Elf` reader implementation.
- Important symbols/configuration: defines `SHF_SUNW_ABSENT`, local `SEC_DECOMPRESSED`, ancillary tags `ANC_SUNW_*`, `Elf_Data`, and the `Elf::Elf_status` error enum. Inline helpers expose checksum normalization, endianness (`is_Intel()`), ELF class, and datatype.
- Dependencies: imports BFD/ELF internal headers plus project `Data_window` and `Emsg`; forward-declares `DbeFile`, `DwrSec`, `Symbol`, `Vector`, `Map`.
- Integration role: makes `Elf` both a byte-window (`Data_window`) and message source (`DbeMessages`), with public state for discovered debug/ancillary files and discovered section indices used elsewhere in the profiler.
- Risks: many mutable fields are public (`status`, `ancillary_files`, section indices, `dwarf`), so callers can observe or alter partially initialized state; ownership rules are implicit rather than encoded in types.
- Study notes: `Elf64_Dyn` and `Elf64_Ancillary` are intentionally opaque here and concretized in `Elf.cc`; this header is the ABI surface consumers use to read sections, symbols, and debug-link relationships.

## `sources/binutils-gdb/gprofng/src/Emsg.cc`
- Purpose: message construction and queue management for experiment/collector diagnostics, including translation from numeric message codes to formatted human-readable text.
- Important symbols/configuration: `Emsg` has three constructors: raw i18n text, `StringBuilder`, or `(warn, flavor, param)` with a very large `switch` mapping `COL_ERROR_*`, `COL_WARN_*`, and `COL_COMMENT_*` constants into text. `DbeMessages::append_msg()` is a printf-style variadic front door.
- Dependencies: project utilities `xstrdup`, `dbe_strdup`, `dbe_sprintf`, `Dprintf`, `Vector`, and `StringBuilder`; message numeric constants from `Emsgnum.h`.
- Integration role: shared diagnostics substrate. `Elf` inherits `DbeMessages`, so ELF parsing warnings/errors are accumulated with the same mechanism as collector/parser/archive messages.
- Risks: switch tables in `Emsg::Emsg(w,f,param)` must stay synchronized with `Emsgnum.h`; `appendqueue()` relinks another queue’s nodes without clearing the donor queue, so callers must follow the `mark_clear()` protocol to avoid double deletion; `append_msg()` casts `vsnprintf` length into `size_t`, so a negative return would misbehave.
- Study notes: deduplication exists only in `Emsgqueue::append(Cmsg_warn,char*)`, not in `DbeMessages::append_msg()`; debug logging prints `"Warning: ..."` for every appended message regardless of severity.

## `sources/binutils-gdb/gprofng/src/Emsg.h`
- Purpose: declarations for diagnostic message objects, intrusive message queues, and the reusable `DbeMessages` mixin.
- Important symbols/configuration: `Cmsg_warn` classifies messages (`WARN`, `ERROR`, `FATAL`, `COMMENT`, `PARSER`, `ARCHIVE`). `Emsg` stores `warn`, `flavor`, `par`, `text`, and public `next`. `DbeMessages::append_msg()` is annotated with `format(printf, 3, 4)`.
- Dependencies: `Emsgnum.h` for flavor codes and `vec.h` for `Vector<Emsg*>`.
- Integration role: lightweight, reusable plumbing for any subsystem that needs to accumulate human-readable diagnostics.
- Risks: raw ownership everywhere, intrusive `next` pointer exposed to friend queue logic, and `DbeMessages::msgs` is public so callers can bypass encapsulation.
- Study notes: `Emsgqueue` is a linked-list queue, while `DbeMessages` stores messages in a `Vector`; the codebase uses both styles.

## `sources/binutils-gdb/gprofng/src/Emsgnum.h`
- Purpose: central numeric registry for collector errors, warnings, and comments.
- Important symbols/configuration: `COL_ERROR_*` occupy low integers starting at `0`, warnings start at `200`, comments at `400`. The names map directly to the formatting switch in `Emsg.cc`.
- Dependencies: none beyond preprocessor inclusion.
- Integration role: stable symbolic IDs for serialized or cross-module message reporting; keeps UI-facing formatting separate from producers that only emit codes/params.
- Risks: plain macros pollute the global namespace; additions require manual updates in `Emsg.cc` or messages fall into the default `"Number %d"` path.
- Study notes: the comments document intended semantics and are useful when reading old experiment formats or collector code that only stores numeric flavors.

## `sources/binutils-gdb/gprofng/src/ExpGroup.cc`
- Purpose: groups related `Experiment` objects and derives a comparable set of `LoadObject`s for cross-experiment analysis.
- Important symbols/configuration: constructor canonicalizes `name`, allocates `exps`, initializes `groupId`, `founder`, and bumps static `phaseCompareIdx`. `append()` deduplicates by pointer and sets first experiment as `founder`. `get_founders()` filters experiments whose `founder_exp == NULL`.
- Dependencies: `Experiment`, `LoadObject`, `DbeSession`, `Vector`, `DefaultMap`, plus utility functions like `canonical_path`, `get_basename`, `dbe_strcmp`.
- Integration role: comparison/scoping layer above raw experiments. `create_list_of_loadObjects()` unions `exp->loadObjs`; `get_comparable_loadObject()` picks the corresponding object in the group using pointer identity first, then executable status, basename, platform, and for dynamic objects `uarglist`.
- Risks: `loadObjs`/`loadObjsMap` are built lazily once and never invalidated when `append()` or `drop_experiment()` mutate `exps`, so cached load-object lists can go stale; matching by basename/platform/args is heuristic and may mis-pair similarly named binaries.
- Study notes: `loadObjsMap` stores `size()` as a truthy marker rather than a zero-based index; `phaseCompareIdx` changes in ctor/dtor only, suggesting an external cache-generation mechanism not shown here.

## `sources/binutils-gdb/gprofng/src/ExpGroup.h`
- Purpose: declaration of the experiment-group container used for multi-experiment comparison.
- Important symbols/configuration: public members expose `exps`, `loadObjs`, `loadObjsMap`, `founder`, `name`, `groupId`, and static `phaseCompareIdx`; methods cover membership management and load-object comparison.
- Dependencies: `vec.h`, `Map.h`, and forward declarations for `Experiment` and `LoadObject`.
- Integration role: thin interface around a mutable aggregation object; consumers are expected to inspect fields directly as well as call helper methods.
- Risks: public mutable containers make invariants easy to break from outside the class; no explicit cache invalidation API for `loadObjs`.
- Study notes: header is minimal because most policy lives in `ExpGroup.cc`; understanding behavior requires reading the comparison heuristics there.

## `sources/binutils-gdb/gprofng/src/Exp_Layout.cc`
- Purpose: binary-layout helpers for experiment packets. It decodes 32-bit and 64-bit `prusage` records, exposes microstate vectors, and provides stack-selection helpers for packet views.
- Important symbols/configuration: local ABI structs `raw_prusage_32`/`raw_prusage_64` mirror on-disk `/proc`-style usage records; `PrUsage::bind32()`/`bind64()` optionally byte-swap every field and convert `timestruc_*` to `hrtime_t` with `timestruc2hr`. `CommonPacket` carries tags, timestamp, Java-thread pointer, frame info, and native/user stacks.
- Dependencies: `CallStack`, `DbeSession`, `Function`, `Table`, `DataView`, `Histable`, experiment packet headers (`gp-experiment.h`, `data_pckts.h`), and utility macros like `SWAP_ENDIAN`, `NANOSEC`.
- Integration role: bridges raw packet bytes and higher-level analysis. `getMstateValues()` emits the fixed ordering expected by `PROP_MSTATE`/`LMS_*`; `CommonPacket::getStack()` selects native vs user vs expert stack view, including JVM-overhead and “Java unknown” fallback logic; free functions mirror that selection for `DataView` rows.
- Risks: ABI-sensitive local structs must exactly match recorded experiment formats; endian swapping is repetitive and field-by-field, so omissions would be subtle; `CommonPacket::getStack(VMODE_EXPERT)` dereferences the first user-stack PC without visible null checks; static `jvm_overhead` is an untyped global placeholder.
- Study notes: the comment says `PrUsage` expanded to 64-bit in experiment versions 6 and 7, so version-aware parsing matters; `getMstateValues()` asserts exact microstate count, which is useful when tracing layout assumptions.

## `sources/binutils-gdb/gprofng/src/Exp_Layout.h`
- Purpose: declarations for packet-layout support types used by experiment readers and table/view code.
- Important symbols/configuration: `PrUsage` exposes decoded timing/counter fields and size/bind helpers; `CommonPacket` defines shared per-sample metadata and stack accessors; `FramePacket` models captured stacks, Java stack encoding (`bci`, method pairs), and truncation/leaf markers.
- Dependencies: system time/types headers plus project `dbe_types.h`, `gp-experiment.h`, `data_pckts.h`, `ABS.h`, `Data_window.h`, `Histable.h`, `vec.h`.
- Integration role: common data model for readers and higher-level analyses that interpret stack samples and resource-usage packets.
- Risks: nearly all members are raw pointers with implicit ownership/lifetime; `FramePacket` has no constructor here, so callers must initialize all fields before using helpers like `stackSize()` or `isTruncatedStack()`.
- Study notes: `CommonPacket` is explicitly labeled “use only for RacePacket”; `FramePacket` helper methods reveal the serialized Java stack convention and special marker values (`SP_LEAF_CHECK_MARKER`, `SP_TRUNC_STACK_MARKER`, `SP_FAILED_UNWIND_MARKER`).
