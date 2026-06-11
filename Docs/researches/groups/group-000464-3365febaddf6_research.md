## `sources/binutils-gdb/gprofng/src/ClassFile.cc`
- Purpose: implements Java `.class` parsing for `gprofng`, including constant-pool decoding, attribute scanning, Java method discovery, line-number mapping, and bytecode disassembly.
- Important symbols: `DataInputStream` is the local big-endian bounded reader; `BinaryConstantPool` parses/lazily resolves constant-pool strings; `ClassFile::readFile()` builds `JMethod` objects and source mappings; `printCodeSequence()` formats JVM bytecodes; `get_java_file_name()` converts class names to source/class paths.
- Dependencies: tightly coupled to `Module`, `DbeSession`, `JMethod`, `DbeFile`, `StringBuilder`, and the repo’s allocation/error helpers (`xmalloc`, `dbe_strdup`, `append_msg`, `Dprintf`).
- Integration role: turns raw class files into `Module`/`Function` metadata so higher layers can show Java source, map bytecode PCs to lines, and disassemble method bodies.
- Risks: manual parser with raw offsets/pointers; many helpers use static buffers (`access_flags_to_str`, type/offset formatters), so output is not thread-safe; `convertName()` mutates cached constant-pool strings in place; `printCodeSequence()` appears to mishandle `multianewarray` by not consuming the dimensions byte, which can desynchronize later decoding.
- Study notes: `readAttributes()` is the core semantic pass; `Code` stores bytecode location/size into `JMethod`, `LineNumberTable` accumulates `ByteCodeInfo`, and the post-pass at the end of `readFile()` pushes line mappings into `JMethod::add_PC_info()`.

## `sources/binutils-gdb/gprofng/src/ClassFile.h`
- Purpose: declares `ClassFile` as a `Module` subclass specialized for Java class files.
- Important symbols: overrides `readFile()` and `get_disasm()`, exposes static `get_java_file_name()`, and keeps parser state in `cf_buf`, `input`, `bcpool`, `cur_jmthd`, name fields, and `byteCodeInfo`.
- Dependencies: inherits from `Module`; forward-declares `DataInputStream`, `BinaryConstantPool`, `JMethod`, `StringBuilder`, `ByteCodeInfo`.
- Integration role: this is the ABI boundary other `gprofng` code uses for Java module loading/disassembly without needing constant-pool details.
- Risks: raw-pointer ownership everywhere, no copy/move controls shown, and helper methods imply this type is stateful and single-use per loaded file.
- Study notes: the private API mirrors the parser phases in the `.cc`: file open, opcode naming, attribute scan, constant rendering, instruction rendering.

## `sources/binutils-gdb/gprofng/src/Command.cc`
- Purpose: central command registry/parser/help generator for the `er_print` command language.
- Important symbols: `cmd_lst[]` is the authoritative command table; `get_command()` performs prefix matching with ambiguity detection and special handling for `-version`, `-help`, comments, stdin, and `-whoami=`; `print_help()` and `fmt_help()` render usage text; `init_desc()` lazily populates human-readable descriptions/headers.
- Dependencies: `Command.h` enums/table types, `DbeSession` for index-object-name lookup fallback, and `StringBuilder` for help formatting.
- Integration role: all textual command entry points depend on this file to translate tokens into `CmdType` values and expected argument counts.
- Risks: `CmdType` and `cmd_lst[]` must stay manually synchronized; prefix matching is permissive by design, so additions can create new ambiguities; global static description/header pointers are lazily initialized and not concurrency-safe.
- Study notes: the command list ordering matters semantically, not just cosmetically: help output stops at `HELP` or `HHELP`, and parser recognition stops at `LAST_CMD`.

## `sources/binutils-gdb/gprofng/src/Command.h`
- Purpose: defines the command vocabulary, parser-facing metadata, and small UI tab metadata.
- Important symbols: `enum CmdType` is the full token space, including real commands, help sentinels, internal-only tokens, and parser error returns; `Cmdtable` describes a command string/alias/help line; `Command` exposes the static parser/help API; `DispTab` stores GUI tab visibility/order/availability.
- Dependencies: pulls in metrics/history/types/vector/enums headers because command handling spans many report types.
- Integration role: shared contract between parser, help system, and any code dispatching on command tokens.
- Risks: enum ordering is partly protocol, not just style; comments explicitly require matching `Command.cc`, so edits here have cross-file behavior impact.
- Study notes: `DEFAULT_METRICS`, `DEFAULT_SORT`, and token strings like `ALL_CMD`/`ANY_CMD` are configuration defaults consumed elsewhere.

## `sources/binutils-gdb/gprofng/src/CompCom.cc`
- Purpose: parses and formats compiler-commentary records stored in an ELF section.
- Important symbols: `compcom_open()` walks section payload records, validates sizes/alignment, matches a source file via callback, and initializes `msgs`, `params`, `strs`; `compcom_format()` decodes one message, consults metadata from `comp_com.c`, interprets typed parameters, optionally demangles names, and returns formatted text plus visibility.
- Dependencies: `Elf` wrapper for endian-safe field decoding and section access, `comp_com.h`/included `comp_com.c` for message catalogs and parameter schemas, `demangle.h`, `StringBuilder`, and `util` formatting helpers.
- Integration role: feeds annotated source/disassembly views with compiler-generated commentary tied to line numbers and instruction addresses.
- Risks: heavy pointer arithmetic over packed binary data; failures mostly return `0`/`NULL` with stderr warnings rather than structured diagnostics; parameter handling is varargs-fragile because integer parameters are cast through `char *`; memory ownership looks inconsistent (`delete demName` in one path vs `free()` elsewhere).
- Study notes: `ccm_vis_init`, `ccm_vis_index`, `ccm_num_params`, and related helpers come from the included generated commentary metadata, so behavior is table-driven rather than hardcoded per message.

## `sources/binutils-gdb/gprofng/src/CompCom.h`
- Purpose: declares compiler-commentary parsing/formatting types.
- Important symbols: `CompComment` holds ELF/section state and exposes `compcom_open()` plus `compcom_format()`; `ComC` is a simple record for one rendered comment with section/type/visibility/line/text.
- Dependencies: `comp_com.h` for binary layout types like `compmsg`; forward dependency on `Elf`; callback typedef `CheckSrcName`.
- Integration role: lightweight interface used by source/disassembly annotation code without exposing the section-walking details.
- Risks: all internal buffers are raw pointers into section storage, so lifetime depends on the backing ELF data remaining valid.
- Study notes: `ComC` owns `com_str` and frees it in the destructor; `CompComment` itself does not show deep ownership of parsed arrays because it references in-place section data.

## `sources/binutils-gdb/gprofng/src/DataObject.cc`
- Purpose: implements `DataObject`, the hierarchy node used to represent profiled data objects, structure fields, and placeholder/error objects.
- Important symbols: `get_addr()` synthesizes sortable pseudo-addresses from IDs/offsets; `get_offset_mark()` and `get_offset_name()` derive structure-layout annotations; `set_dobjname()` builds canonical display names based on parent/special buckets; `find_dbeEA()` maintains a sorted per-object `DbeEA` list by effective address.
- Dependencies: `DbeSession` for special singleton objects and hash-table updates, `Histable` base behavior, `util` allocation helpers, and `dbe_structs` types.
- Integration role: provides the object identity/name/address semantics that `DataSpace` and histogram/report code aggregate over.
- Risks: naming mutators replace `name`/auxiliary strings without obvious cleanup of any previous `name`; pseudo-address encoding is intentionally synthetic and the comment already notes ordering/collision caveats; `find_dbeEA()` assumes the vector remains sorted.
- Study notes: the special parents `<Scalars>` and `<Unknown>` affect naming and addressing rules, so many behaviors are category-specific rather than generic tree logic.

## `sources/binutils-gdb/gprofng/src/DataObject.h`
- Purpose: declares the `DataObject` abstraction and exported placeholder-name strings used across dataspace reporting.
- Important symbols: public fields `size`, `offset`, `parent`, `scope`, `master`; helpers for typed/instance names; `UNSPECIFIED_ID`; lookup/mutation helpers like `set_dobjname()`, `get_offset_name()`, and `find_dbeEA()`.
- Dependencies: `dbe_structs.h` and `Histable.h`; exposes `Vector<DbeEA*>` only internally.
- Integration role: shared data model for dataspace metrics, layout views, and master/child aggregation.
- Risks: most state is public and mutable, so callers can bypass invariants; ownership and lifetime rules for strings/parents/masters are implicit.
- Study notes: `get_unannotated_name()` preserves a raw object name separate from user-facing names prefixed by special buckets.

## `sources/binutils-gdb/gprofng/src/DataSpace.cc`
- Purpose: computes dataspace histograms from hardware-profile events and builds structure-layout views.
- Important symbols: global `DOBJ_*` strings and `ABS_RT_CODES`/`ABS_PP_CODES` map unresolved-address conditions into synthetic objects; `get_hist_obj()` resolves an event to a cached `DataObject`, sometimes by walking callstack/module metadata; `compute_metrics()` aggregates event intervals into `Hist_data`; `get_layout_data()` expands aggregate objects into display rows with fillers/padding.
- Dependencies: broad integration with `DbeView`/`DataView`, `Experiment`, `Collection_params`, `CallStack`, `Function`, `Module`, `LoadObject`, `MetricList`, `Metric`, `Hist_data`, `Application`, and `DbeSession`.
- Integration role: this is the bridge from raw sampled hardware-address events to the reportable “data object” domain used by tables and GUI layouts.
- Risks: very high coupling; per-event linear scans over `mod->infoList` can be expensive; temporary filler/blank `DataObject`s are heap-allocated with ownership delegated indirectly to histogram items; mutable caching into `PROP_HWCDOBJ` changes `DataView` state during metric computation.
- Study notes: metric aggregation mode matters a lot: `ALL` rolls up through parents, `LAYOUT`/`DETAIL` also seed zero-metric children for structural completeness, and `SELF` only accumulates for the selected object/ancestor path.

## `sources/binutils-gdb/gprofng/src/DataSpace.h`
- Purpose: declares the dataspace aggregation service used by report code.
- Important symbols: `compute_metrics()` for building `Hist_data`, `get_layout_data()` for annotated layout output, static `status_str()`, and private `get_hist_obj()` resolver.
- Dependencies: depends on histogram/metric/layout headers and forward-declared `DbeView`/`DataView`.
- Integration role: narrow public facade over the much more coupled implementation in `DataSpace.cc`.
- Risks: interface exposes little about caching or mutation, but implementation mutates `DataView` and depends heavily on session-global state.
- Study notes: constructor only stores a `DbeView*`; most real behavior is deferred to session/experiment data at compute time.

## `sources/binutils-gdb/gprofng/src/DataStream.cc`
- Purpose: adds sequential, span-bounded reading on top of `Data_window`.
- Important symbols: constructor sets default span to the whole file; `set_span()` clamps a `(file_offset, size)` window to file bounds; `read(void*, int64_t)` reads from current span and advances `span_offset`.
- Dependencies: inherits `Data_window`; uses its `get_fsize()` and `get_data()`.
- Integration role: convenient streaming reader for binary formats that want sequential access without reimplementing window management.
- Risks: reads silently truncate at end-of-span rather than signaling EOF separately; stateful cursor makes instances non-reentrant.
- Study notes: the templated `read(Key_t&)` in the header adds endian swapping automatically via `need_swap_endian`.

## `sources/binutils-gdb/gprofng/src/DataStream.h`
- Purpose: declares the sequential file reader wrapper.
- Important symbols: `set_span()`, raw `read()`, and templated typed `read()` that performs byte swapping when needed.
- Dependencies: directly builds on `Data_window`.
- Integration role: used by binary parsers that need a simple “read next record” API on top of the lower-level window abstraction.
- Risks: caller must inspect returned byte counts; partial reads of typed values are possible and only exact-size reads trigger byte swapping.
- Study notes: `span_offset`, `span_size`, and `span_fileoffset` are the entire stream state, so seeking is only supported indirectly via `set_span()`.

## `sources/binutils-gdb/gprofng/src/Data_window.cc`
- Purpose: core raw-file access layer for experiment/binary data, supporting either mmap-backed or buffered sliding windows.
- Important symbols: constructor opens file, records size, and optionally mmaps the whole file in debug builds; `bind()` remaps/reloads a window covering a requested span; `get_data()` returns a pointer or copy; `copy_to_file()` streams window contents to another fd.
- Dependencies: POSIX file/mmap APIs plus repo helpers like `xmalloc` and `read_from_file`.
- Integration role: foundational I/O utility under `DataStream` and likely other binary readers, abstracting page alignment, remap size, and endian decoding support.
- Risks: returned pointers can become invalid after later `bind()` calls; not thread-safe; mmap/remap logic is subtle and mixes constructor-wide mapping with sliding-window remaps; in the mmap remap path, the code reopens `myfd` but calls `mmap(..., fd, ...)`, which looks fragile if `fd == -1`.
- Study notes: `MINBUFSIZE` and `WIN_ALIGN` shape buffered I/O behavior; debug builds can enable mmap via `DBE_USE_MMAP`, otherwise buffered reads appear to be the normal path.

## `sources/binutils-gdb/gprofng/src/Data_window.h`
- Purpose: declares the low-level windowed file-access abstraction and endian/alignment helpers.
- Important symbols: `Span`, `bind()`, `get_data()`, `copy_to_file()`, `get_align_val()`, and templated `decode()`; public `need_swap_endian` and `fname`.
- Dependencies: only `util.h` directly, but the implementation relies on OS file APIs.
- Integration role: shared base class for any reader needing random-access spans over binary files while hiding mmap/buffer details.
- Risks: `need_swap_endian` is public mutable state; `get_align_val()` special-cases values larger than `int` by copying two `uint32_t` words, so it assumes an 8-byte layout rather than being fully generic.
- Study notes: `decode()` is the key convenience primitive for parsers layered on this class: it combines unaligned-safe value extraction with optional endian swapping.
