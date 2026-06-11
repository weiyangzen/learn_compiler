## `sources/binutils-gdb/gdb/symtab.h`
- Purpose: central GDB symbol-table interface. It defines symbol identity, lookup naming rules, storage layout for full/minimal symbols, line tables, compilation-unit/file symbol tables, and the public lookup/search/completion APIs used across `symtab.c`, language frontends, debug readers, and address-to-source resolution.
- Important symbols/config: `symbol_name_match_type` controls wildcard/full/search-name/expression matching; `lookup_name_info` caches per-language lookup forms and hashes, with Ada (`ada_lookup_name_info`) and demangling (`demangle_for_lookup_info`) specializations; `general_symbol_info` is the shared low-level symbol payload; `minimal_symbol` models cheap global/address mappings; `symbol` adds type/domain/location ownership and per-location impl indirection via `symbol_impls`.
- Dependencies/integration: pulls in language/type/frame/completion utilities plus DWARF call-site support, regexes, iterator/range helpers, and obstack allocation. The header exposes hooks for runtime-registered location implementations (`register_symbol_*_impl`), PC-to-symbol/source mapping (`find_*`, `lookup_*`, `find_sal_*`), completion, global-symbol search, and IFUNC resolution.
- Risks/study notes: many structs are explicitly “space critical”, so field order, bit widths, unions, and POD assumptions are ABI/memory-sensitive. `lookup_name_info` stores `std::string_view`, so caller-owned name lifetime matters; the rvalue-string constructor is deleted to prevent dangling views. Relocation/copy-relocation handling (`maybe_copied`, section fixups, unrelocated vs relocated addresses) is subtle. Good study path: trace `lookup_name_info` -> `symbol_matches_search_name` -> `lookup_symbol*`, then `symbol`/`minimal_symbol` relocation and `symtab`/`compunit_symtab` ownership.

## `sources/binutils-gdb/gdb/syscalls/Makefile`
- Purpose: tiny generation driver for syscall XMLs from `*.xml.in` templates.
- Important config: `FILES=$(shell ls *.xml.in | grep -v linux-defaults.xml.in | sed 's/\.in//')` selects all template files except the defaults source, and `all` runs `xsltproc --output $$f apply-defaults.xsl $$f.in` for each.
- Dependencies/integration: depends on `xsltproc`, `apply-defaults.xsl`, the `*.xml.in` inputs, and the excluded `linux-defaults.xml.in` data that the stylesheet presumably merges in. Generated `*.xml` files are the consumable artifacts for GDB syscall metadata.
- Risks/study notes: `ls | grep | sed` is shell-fragile and assumes simple filenames; there are no explicit per-file targets or dependency tracking, so rebuilds are coarse/manual. The file makes clear that `.xml` should be treated as generated output and `.xml.in` as the editable source.

## `sources/binutils-gdb/gdb/syscalls/aarch64-linux.xml`
- Purpose: generated AArch64 Linux syscall catalog for GDB, mapping syscall names to numbers and tagging many with semantic `groups` such as `descriptor`, `file`, `memory`, `network`, `signal`, `process`, and `ipc`.
- Important data: root is `<syscalls_info>` under `gdb-syscalls.dtd`; numbering starts at `io_setup=0` and extends through recent syscalls like `mseal=462` and xattr-at variants `463-466`. Large numeric gaps are preserved, so this is a sparse ABI table, not a dense index.
- Dependencies/integration: comments say it was generated from Linux `<sys/syscall.h>`. The `groups` attributes are not kernel-originated here; they are added during GDB’s XML generation pipeline and are likely used for syscall classification/filtering in debugger features.
- Risks/study notes: generated metadata can drift from current kernel ABIs if regeneration lags. Ungrouped entries indicate incomplete classification, not necessarily low importance. Study together with the `.xml.in` source to distinguish kernel-derived numbers from GDB-added grouping annotations.

## `sources/binutils-gdb/gdb/syscalls/aarch64-linux.xml.in`
- Purpose: editable/generated-source template for the AArch64 syscall table before defaults/classification are applied.
- Important data: contains the same syscall names/numbers as the final XML but no `groups` attributes. It keeps sparse numbering and recent syscalls through `removexattrat=466`.
- Dependencies/integration: declares `<!DOCTYPE feature SYSTEM "gdb-syscalls.dtd">` while using a `<syscalls_info>` root; the final generated XML switches to `<!DOCTYPE syscalls_info ...>`, so the XSLT stage is doing structural cleanup in addition to adding defaults/groups.
- Risks/study notes: this file is the likely hand-maintained or imported kernel-facing source of truth for numbering. Any edits to classification should probably happen in defaults/XSL, not here. The DOCTYPE/root mismatch is worth remembering when debugging generation issues.

## `sources/binutils-gdb/gdb/syscalls/amd64-linux.xml`
- Purpose: generated x86-64 Linux syscall metadata with GDB-specific group classification.
- Important data: sourced from `arch/x86/entry/syscalls/syscall_64.tbl`; includes classic low numbers (`read=0`, `write=1`) through newer entries like `mseal=462` and xattr-at `463-466`. It also preserves architecture-specific entries such as `uretprobe=335`.
- Dependencies/integration: depends on the syscall table format from the Linux x86 tree plus the XML defaults/XSL pipeline that injects `groups`. The result is a target-specific ABI description GDB can use for syscall naming and grouping.
- Risks/study notes: x86-64 includes legacy/odd entries (`create_module`, `query_module`, `afs_syscall`, `tuxcall`) alongside modern ones, so consumers must not assume current usability from presence alone. Compare with AArch64/ARM to see how numbering and availability differ per architecture even when names overlap.

## `sources/binutils-gdb/gdb/syscalls/amd64-linux.xml.in`
- Purpose: preprocessed/template version of the AMD64 syscall table, carrying names and numbers without semantic groups.
- Important data: mirrors the final XML’s syscall coverage and sparse numbering, including architecture-specific `uretprobe=335` and the modern `424-466` range.
- Dependencies/integration: the source comment pins provenance to Linux `syscall_64.tbl`. The generation pipeline adds `groups` and normalizes the top-level declaration into the shipped XML.
- Risks/study notes: because `.xml.in` lacks groups, downstream behavior that depends on syscall categories cannot be audited from this file alone. Use it to validate numbering/source provenance; use the generated `.xml` to validate GDB classification output.

## `sources/binutils-gdb/gdb/syscalls/arm-linux.xml`
- Purpose: generated ARM Linux syscall catalog with GDB grouping annotations, covering both legacy ARM EABI/OABI-era entries and newer Linux syscalls.
- Important data: comments cite `arch/arm/tools/syscall.tbl` and `arch/arm/include/uapi/asm/unistd.h`. The table includes obsolete/removed syscall names retained in-place with comments, time64 variants (`403+`), ARM-private calls (`ARM_breakpoint`..`ARM_get_tls` at `983041-983046`), and grouping tags on many entries.
- Dependencies/integration: this is architecture- and ABI-specific metadata consumed by GDB; unlike simpler arches, ARM visibly merges multiple kernel sources and retains removed historical numbers for compatibility/reference.
- Risks/study notes: removed syscalls remain present, so presence does not imply runtime availability. The mixture of legacy, time64, and ARM-private pseudo-syscalls makes this file especially useful for ABI-history study but risky for naïve tooling that assumes monotonic modern Linux coverage.

## `sources/binutils-gdb/gdb/syscalls/arm-linux.xml.in`
- Purpose: ARM syscall template/source before GDB’s grouping/default pass.
- Important data: preserves the same breadth as the final ARM XML, including commented “removed” historical syscalls, time64 entries, and ARM-private syscall numbers above the standard range.
- Dependencies/integration: uses the same two Linux source files as provenance. As with other `.in` files, it omits `groups`, so semantic classification is external to this file.
- Risks/study notes: this file is the best view of raw numbering/history for ARM, while the generated XML is the best view of GDB consumption semantics. When studying ARM support, track where removed entries are intentionally preserved so code does not accidentally treat them as generation mistakes.

## `sources/binutils-gdb/gdb/syscalls/bfin-linux.xml`
- Purpose: generated Blackfin Linux syscall table with GDB group annotations.
- Important data: provenance is an explicit `gawk` extraction over `/usr/src/linux/arch/blackfin/include/asm/unistd.h`, which suggests this target’s source data was scraped more directly than the table-based architectures. Coverage ends much earlier than the mainstream arch files here, reaching `prlimit64=373`.
- Dependencies/integration: integrates the raw extracted syscall names/numbers with the same default-grouping pipeline used elsewhere. It includes Blackfin-specific entries like `bfin_spinlock`, `sram_alloc`, `sram_free`, and `dma_memcpy`, reflecting arch-local ABI surface.
- Risks/study notes: Blackfin is atypical and more frozen-looking; missing newer syscalls relative to AArch64/AMD64/ARM may reflect kernel support reality rather than stale generation alone. Because the source comment is a shell one-liner, reproduction depends on local kernel headers and exact extraction conventions.

## `sources/binutils-gdb/gdb/syscalls/bfin-linux.xml.in`
- Purpose: pre-default/template Blackfin syscall list used to generate the grouped XML.
- Important data: same syscall set/numbers as the final file, including Blackfin-specific calls and coverage only through `prlimit64=373`; no `groups` attributes are present.
- Dependencies/integration: directly tied to the visible `gawk` extraction recipe from Blackfin `unistd.h`, then transformed by `apply-defaults.xsl` into the shipped XML.
- Risks/study notes: because this arch uses a header scrape rather than a structured syscall table, regeneration may be more sensitive to kernel header formatting changes. For Blackfin study, compare `.xml.in` and `.xml` to separate raw ABI enumeration from GDB’s categorization layer.
