## `sources/binutils-gdb/gold/attributes.cc`
- Purpose: implements parsing, merging, sizing, and serialization of ELF object attribute sections for `gold`, including per-vendor attribute blocks and final output emission.
- Important symbols:
  - `Object_attribute::size`, `is_default_attribute`, `write`: encode attributes as ULEB128 tag/value pairs plus optional NUL-terminated strings; default-valued attributes are omitted unless the type disallows defaults.
  - `Vendor_object_attributes::{size,new_attribute,get_attribute,write}`: manage known tags in a fixed array and unknown tags in a map, and emit one vendor subsection with vendor name, `Tag_File`, and attribute payload.
  - `Attributes_section_data::{Attributes_section_data,merge,write,size}`: parse raw section bytes beginning with `'A'`, keep per-vendor state, merge only target-independent compatibility metadata, and re-emit the section.
  - `Output_attributes_section_data::do_write`: marshals in-memory attributes into the output file view.
- Dependencies/configuration:
  - Uses `parameters->target()` hooks for vendor name, tag reorder (`attributes_order`), vendor-specific argument typing, and target standard vendor string.
  - Uses `int_encoding.h` ULEB128 helpers and `elfcpp`/vector insertion helpers for fixed-width integer encoding.
- Integration role: this is the linker-side representation of `.attributes`-style metadata. It both consumes input object attributes and synthesizes the output section written by `Output_section_data`.
- Risks:
  - `Object_attribute::matches` appears logically wrong: it returns true when integer values differ but string values match, despite the comment saying both values must match. If used, it would invert integer equality semantics.
  - Parsing trusts embedded C strings via `strlen` without explicit subsection-bound checks before every read; malformed inputs could rely on outer size clipping only.
  - `Vendor_object_attributes::new_attribute` asserts that unknown tags are inserted only once; duplicate tags in one vendor subsection would trip assertions in checked builds.
- Study notes: track the two vendor namespaces only: processor-specific (`OBJ_ATTR_PROC`) and `"gnu"` (`OBJ_ATTR_GNU`). The parser ignores `Tag_Section`/`Tag_Symbol` payloads entirely; only file-scope attributes are retained.

## `sources/binutils-gdb/gold/attributes.h`
- Purpose: declares the attribute data model used by `gold` to represent ELF object attributes and emit them as an output section.
- Important symbols:
  - `Object_attribute`: stores type flags, integer value, and string value; static helpers classify attribute layouts.
  - `Object_attribute::arg_type`: dispatches attribute argument typing to either target-specific logic or `gnu_arg_type`.
  - `Vendor_object_attributes`: owns one vendor’s known-tag array (`NUM_KNOWN_ATTRIBUTES = 71`) plus dynamically allocated unknown-tag map entries.
  - `Attributes_section_data`: top-level container over vendor attribute sets with merge/write APIs.
  - `Output_attributes_section_data`: `Output_section_data` adapter for final file emission.
- Dependencies/configuration:
  - Depends on global `parameters`, `target.h`, `output.h`, and `reduced_debug_output.h`.
  - `gnu_arg_type` encodes GNU attribute convention: odd tags are strings, even tags integers, except `Tag_compatibility`, which is both.
- Integration role: header establishes the interface between target-specific attribute rules and generic section parse/write logic.
- Risks:
  - `Object_attribute::int_value_` is stored as `int` in the class but exposed/set as `unsigned int`; mixed signedness may matter if large values are used.
  - Manual ownership in `Other_attributes` means copy/destruction correctness depends on the custom copy constructor and destructor paths.
- Study notes: `known_attributes_` is an optimization for frequent low-numbered tags; higher-numbered tags use heap allocation and ordered map storage.

## `sources/binutils-gdb/gold/binary.cc`
- Purpose: converts an arbitrary binary input file into an in-memory synthetic ELF relocatable object so the linker can treat raw blobs like ordinary input.
- Important symbols:
  - `Binary_to_elf::convert`: runtime dispatch to sized/endian-specific template instantiations based on requested output ABI.
  - `Binary_to_elf::sized_convert<size,big_endian>`: opens the input file, reads its bytes, builds ELF metadata, creates `.data`, `.symtab`, `.strtab`, `.shstrtab`, and emits `_binary_<name>_{start,end,size}` symbols.
  - `write_file_header`, `write_section_header`, `write_symbol`: low-level ELF structure encoders using `elfcpp::*_write`.
- Dependencies/configuration:
  - Uses `File_read` for file mapping, `Stringpool` for `.strtab`/`.shstrtab`, `safe-ctype.h` for filename mangling, and compile-time `HAVE_TARGET_*` guards for supported ABIs.
  - Alignment is hardcoded to word size (`4` for 32-bit, `8` for 64-bit) for section contents and symbol table layout.
- Integration role: bridges raw binary inputs into the normal object ingestion pipeline by fabricating a minimal ET_REL container instead of teaching later linker stages about a non-ELF format.
- Risks:
  - Symbol name mangling simply replaces non-alphanumerics with `_`; distinct filenames can collide after mangling.
  - No bounds/overflow checks around total `output_size` accumulation are visible here.
  - `write_symbol` uses `typename elfcpp::Elf_types<32>::Elf_WXword` for `st_size` even in 64-bit instantiations; likely intentional typedef compatibility, but worth confirming.
- Study notes: section 1 is deliberately named `.data`, writable, and alignment 1 to match GNU linker behavior and linker script expectations.

## `sources/binutils-gdb/gold/binary.h`
- Purpose: declares the `Binary_to_elf` adapter class for raw binary inputs.
- Important symbols:
  - Public API: constructor with target machine/class/endianness plus filename, `convert`, `converted_data`, `converted_data_leak`, `converted_size`.
  - Private helpers: `sized_convert`, `write_file_header`, `write_section_header`, `write_symbol`.
  - State: target ABI fields, source filename, owned output buffer, output size.
- Dependencies/configuration:
  - Requires `elfcpp.h`; forward-declares `Task` and `Stringpool_template`.
  - Copy/assignment are disabled privately to avoid accidental buffer ownership copying.
- Integration role: small façade exposing “raw file as ELF buffer” behavior to the rest of gold’s input handling.
- Risks:
  - Ownership transfer via `converted_data_leak` is manual and easy to misuse.
  - Class has no reset/reconvert logic; repeated `convert` calls on one instance would overwrite `data_` semantics only if caller manages lifecycle correctly.
- Study notes: the class is intentionally narrow: it does not parse ELF afterward, only manufactures a byte buffer that other code can consume as if it were a mapped ELF object.

## `sources/binutils-gdb/gold/common.cc`
- Purpose: schedules and performs allocation of common symbols into BSS-like output sections, including TLS/small/large common variants and incremental-link special handling.
- Important symbols:
  - `Allocate_commons_task::{is_runnable,locks,run}`: a workqueue task wrapper that waits on a blocker token and then calls `Symbol_table::allocate_commons`.
  - `Sort_commons<size>`: ordering policy for commons by size or alignment, with name tie-breaker for stability.
  - `Symbol_table::allocate_commons`: picks sort policy from `--sort-common`, dispatches by target word size.
  - `Symbol_table::do_allocate_commons<size>` / `do_allocate_commons_list<size>`: filter resolved/non-common symbols, sort, create/find output sections, allocate offsets, and record mapfile entries.
- Dependencies/configuration:
  - Uses global `parameters` for CLI option state, target size, incremental mode, and target-specific flags for small/large common sections.
  - Uses `Layout`, `Output_section`, `Output_data_space`, `Mapfile`, and `Symbol_table` internals.
- Integration role: this is the point where tentative/common definitions become concrete storage in output sections such as `.bss`, `.tbss`, `.sbss`, and `.lbss`.
- Risks:
  - Duplicate symbols can remain in common lists because of forwarder resolution timing; code handles it defensively by rechecking `is_common()`.
  - In incremental mode, failure to allocate from the output section free list triggers `gold_fallback`, forcing a more expensive relink path.
  - Sorting by alignment depends on `value()` of common symbols meaning alignment; that assumption is implicit and should be kept in mind when reading symbol semantics elsewhere.
- Study notes: normal linking builds a fresh `Output_data_space`; incremental mode instead allocates directly from existing section free space, which is the main behavioral split in this file.

## `sources/binutils-gdb/gold/common.h`
- Purpose: declares the workqueue task responsible for common-symbol allocation.
- Important symbols:
  - `Allocate_commons_task`: stores `Symbol_table`, `Layout`, `Mapfile`, and `Task_token* blocker`.
  - Standard task hooks: `is_runnable`, `locks`, `run`, `get_name`.
- Dependencies/configuration:
  - Includes only `workqueue.h`; relies on forward knowledge of `Layout`/`Mapfile`/`Symbol_table` from surrounding codebase context.
- Integration role: lets common allocation participate in `gold`’s task system rather than running ad hoc, ensuring ordering relative to other symbol-table consumers.
- Risks:
  - Very thin wrapper; correctness depends almost entirely on task scheduling/blocker discipline outside this header.
- Study notes: useful as a pointer to where common allocation becomes part of the parallel workqueue model.

## `sources/binutils-gdb/gold/compressed_output.cc`
- Purpose: compresses output debug sections, supports decompression of compressed input sections, and handles both GNU-style `.zdebug_*` and gABI `SHF_COMPRESSED` formats, with optional zstd support.
- Important symbols:
  - `zlib_compress`, `zstd_compress`: internal helpers allocating compressed buffers with room for a header.
  - `zlib_decompress`: inflates possibly concatenated zlib streams into caller-provided output memory.
  - `get_uncompressed_size`: reads the legacy `"ZLIB"` header and returns the stored original size.
  - `decompress_input_section`: detects gABI `SHF_COMPRESSED` headers or legacy `"ZLIB"` headers and decompresses accordingly.
  - `Output_compressed_section::set_final_data_size`: materializes postprocessed section data, selects compression mode from options, writes either `Chdr` or legacy header, adjusts section flags/name, and sets final size.
  - `Output_compressed_section::do_write`: emits either compressed data or fallback uncompressed bytes.
- Dependencies/configuration:
  - Depends on `zlib`, optional `zstd` via `HAVE_ZSTD`, and `parameters->options().compress_debug_sections()` / `optimize()`.
  - Uses target size/endianness to write ELF compression headers correctly.
- Integration role: this is the output-side implementation of debug section compression, and also provides reusable helpers for inflating compressed input sections directly into output buffers.
- Risks:
  - `Output_compressed_section` constructor does not initialize `data_`; later code assumes `data_ == NULL` on compression failure paths, so safe behavior depends on `Output_section` or allocator state not shown here.
  - Failure warning always says `zlib error`, even when compression mode was `zstd` or when compression is unavailable for another reason.
  - `zlib_decompress` rejects anything except exact `Z_STREAM_END` per chunk; malformed or unusual stream layouts may fail hard.
- Study notes: there are two output formats:
  - GNU legacy: prepend `"ZLIB"` + big-endian uncompressed size and rename `.debug_*` to `.zdebug_*`.
  - gABI/zstd: keep section name, set `SHF_COMPRESSED`, emit `Elf{32,64}_Chdr`.

## `sources/binutils-gdb/gold/compressed_output.h`
- Purpose: declares compression/decompression helpers and the `Output_section` subclass used for compressed output sections.
- Important symbols:
  - Free functions `get_uncompressed_size` and `decompress_input_section`.
  - `Output_compressed_section`: constructor stores `General_options`, marks the section as requiring postprocessing, and overrides `set_final_data_size` and `do_write`.
- Dependencies/configuration:
  - Includes `output.h`; depends on `General_options` and ELF flag types.
- Integration role: header exposes the compression machinery to section-building code while hiding the specific zlib/zstd implementation details in the `.cc`.
- Risks:
  - `data_` is declared but not visibly initialized in the constructor here, matching the concern in the implementation.
- Study notes: the design relies on the standard `Output_section` “postprocessing buffer” path rather than compressing incrementally during input merge.

## `sources/binutils-gdb/gold/config.in`
- Purpose: autotools-generated configuration template for `gold`; `configure` turns this into `config.h` with platform, feature, and build-option defines.
- Important configuration symbols:
  - Target/ABI defaults: `GOLD_DEFAULT_{BIG_ENDIAN,MACHINE,OSABI,SIZE}`, `DEFAULT_HASH_STYLE`, `DEFAULT_LD_Z_RELRO`.
  - Feature toggles: `ENABLE_PLUGINS`, `ENABLE_THREADS`, `ENABLE_NLS`, `HAVE_ZSTD`, `HAVE_JANSSON`.
  - Target support gates used by code above: `HAVE_TARGET_32_BIG`, `HAVE_TARGET_32_LITTLE`, `HAVE_TARGET_64_BIG`, `HAVE_TARGET_64_LITTLE`.
  - Environment/system capabilities: large set of `HAVE_*` headers/functions/macros, plus extension-enabling defines like `_GNU_SOURCE`.
- Dependencies/configuration:
  - Enforces inclusion order by erroring if `config.h` is not included before system headers on glibc.
  - Acts as the source of compile-time conditionals seen in `binary.cc` and `compressed_output.cc`.
- Integration role: central compile-time contract between `configure` probes and the C++ sources; determines which codepaths are compiled at all.
- Risks:
  - Misgenerated or stale `config.h` would silently disable ABI backends or compression support via `#ifdef` gating.
  - The file is a template, not authoritative runtime state; research notes should distinguish it from a realized build configuration.
- Study notes: when reading gold sources, treat `HAVE_TARGET_*` and `HAVE_ZSTD` as primary switches that can materially change code availability and behavior.
