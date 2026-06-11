## `sources/bpftrace/src/parser.cpp`
Purpose: implements the recursive-descent front end that turns bpftrace source text into AST nodes, from shebang/C-definition/config/import ordering down to statements, types, and expressions. Important symbols: `parse_program`, `parse_block`, `parse_statement`, `parse_type_annotation`, `parse_attach_point`, `peek_binop`, `consume_layout`, `SavePoint` backtracking, and the builtin-name filter in `is_builtin`; dependencies include `ast::ASTContext`, diagnostics, `util::to_uint`, and source-location/comment tracking in `ctx_`. Integration: this is the parse pass entry (`CreateParsePass`) and also supports expression-only parsing for the C macro expander via `parse_expr()`. Risks/study notes: most complexity is in ambiguous syntax resolution and recovery (`/` predicate vs division, record vs cast vs grouping, C definition vs probe, sigiled statement vs trailing expr), so those lookahead branches are the main regression hotspots.

## `sources/bpftrace/src/parser.h`
Purpose: declares the parser API and all grammar/lexer helper entry points while keeping stateful parsing in one class. Important symbols/configuration: public `parse()`/`parse_expr()`, `SavePoint` for manual rewind, `BinopInfo`, parser cursor state (`input_`, `pos_`, `line_`, `col_`), and the split between root/block/type/expression helper families. Dependencies: AST types/context/pass manager plus standard `optional`, `variant`, and `string_view`. Integration: establishes the parser surface consumed by the parse pass and internal parsing routines used throughout `parser.cpp`. Risks/study notes: the large helper surface reflects how much correctness depends on disciplined state management; `SavePoint` misuse or cursor drift would silently corrupt many grammar paths.

## `sources/bpftrace/src/pcap_writer.cpp`
Purpose: wraps libpcap dump writing for packet output, with a stubbed no-libpcap fallback behind `#ifdef HAVE_LIBPCAP`. Important symbols: `PCAPwriter::open`, `close`, `write`, `pcap_open_dead`, `pcap_dump_open`, and nanosecond-to-`pcap_pkthdr` timestamp conversion via `NSEC_PER_SEC`/`NSEC_PER_USEC`. Dependencies: libpcap ABI when enabled, otherwise only the class interface. Integration: provides optional runtime packet capture file emission without making the rest of the code conditional on libpcap presence. Risks/study notes: `close()` assumes `pd_`/`pdumper_` are valid and the timestamp resolution is truncated to microseconds because classic pcap headers use `tv_usec`.

## `sources/bpftrace/src/pcap_writer.h`
Purpose: declares the thin packet-capture writer abstraction and forward-declares pcap types to avoid a hard header dependency in consumers. Important symbols: `PCAPwriter`, `open`, `close`, `write`, and private raw handles `pd_`/`pdumper_`. Dependencies: only `<cstdint>` and `<string>` at the header level. Integration: keeps libpcap details localized to the implementation while exposing a simple sink-like API. Risks/study notes: members are uninitialized until `open()` runs, so callers must follow the intended lifecycle.

## `sources/bpftrace/src/probe_matcher.cpp`
Purpose: resolves wildcarded or partially specified probes into concrete matches and formats them for listing, including verbose parameter extraction. Important symbols: `get_matches_in_stream`, `get_matches_for_probetype`, `get_matches_for_ap`, `get_probes_for_listing`, `format_matches_for_listing`, and per-source helpers for traceable kernel funcs, BTF-backed fentry/rawtracepoints, DWARF uprobes, and tracepoint format parsing. Dependencies: `BPFtrace`, BTF, kernel/user symbol providers, DWARF parser, demangler, `tracefs`, path and wildcard utilities, plus global `bt_verbose`. Integration: this is the bridge between parsed attach points or `-l` patterns and the actual symbol inventories available from kernel, binaries, BTF, and tracefs. Risks/study notes: behavior is probe-type-specific and ordering-sensitive, especially around BTF availability/module loading, PID-scoped userspace resolution, C++ demangling/parameter stripping, and formatting rules that deliberately quote demangled C++ names for parser compatibility.

## `sources/bpftrace/src/probe_matcher.h`
Purpose: defines the probe-list metadata tables and the `ProbeMatcher` interface for wildcard expansion and listing. Important symbols/configuration: `ProbeListItem`, `SW_PROBE_LIST`, `HW_PROBE_LIST`, `TIME_UNITS`, `SIGNALS`, public match/list APIs, and virtual symbol-source helpers for testability/override. Dependencies: Linux perf event constants, AST attach points, BTF, and kernel/user symbol provider types. Integration: centralizes user-visible probe taxonomy and the service surface used by listing/matching code. Risks/study notes: the static probe tables are ABI/user-interface data as much as code; wrong aliases, perf IDs, or default periods would affect CLI semantics directly.

## `sources/bpftrace/src/probe_types.cpp`
Purpose: converts between textual probe names and `ProbeType` enums and provides stream formatting. Important symbols: `probetype`, `expand_probe_name`, `probetypeName`, and `operator<<`; matching is done against `PROBE_LIST` using lowercase comparison for `probetype()`. Dependencies: `PROBE_LIST` from the header and `util::to_lower`. Integration: shared normalization logic used by parsing, matching, and display code. Risks/study notes: `expand_probe_name()` lowercases the default result but searches aliases using the original input, so case behavior is not perfectly symmetric with `probetype()`.

## `sources/bpftrace/src/probe_types.h`
Purpose: declares the canonical probe-type enum, the user-facing alias table, and the runtime `Probe` metadata structure. Important symbols/configuration: `ProbeType`, `ProbeItem`, `PROBE_LIST` aliases/show flags, conversion helpers, and `Probe` fields for attach path, offsets, watchpoints, iterator pinning, BPF program IDs, and serialization. Dependencies: cereal access, standard containers, and POSIX types. Integration: this is the shared schema connecting parsing, listing, resource tracking, and runtime probe setup. Risks/study notes: `PROBE_LIST` is the single source of truth for probe naming/aliasing, while `Probe::serialize()` omits some in-memory fields (`need_expansion`, `ns`? no, included; e.g. `bpf_prog_id`, `is_session`) so serialized state intentionally or accidentally drops part of the live object state.

## `sources/bpftrace/src/required_resources.cpp`
Purpose: implements binary serialization/deserialization for `RequiredResources` and string rendering for runtime error metadata. Important symbols: `save_state`, two `load_state` overloads, in-memory `Membuf`, and `operator<<` for `RuntimeErrorInfo` message mapping. Dependencies: cereal binary archives and the resource definitions in the header. Integration: supports packaging script metadata with bytecode and later reconstructing it from a file, stream, or raw memory buffer. Risks/study notes: the memory-buffer loader uses `const_cast` to build a streambuf view, so it relies on cereal performing read-only access in practice.

## `sources/bpftrace/src/required_resources.h`
Purpose: defines the serialized runtime metadata bundle that accompanies compiled bpftrace programs. Important symbols/configuration: `RuntimeErrorId`, `PrintfSeverity`, `SourceLocation`, `SourceInfo`, `RuntimeErrorInfo`, and the large `RequiredResources` aggregate covering async call metadata, scratch-buffer sizing, map/probe metadata, global vars, runtime error tables, and probe classification vectors. Dependencies: AST locations/calls, formatting/types/map metadata, globals, probe definitions, cereal, and BPF helper IDs. Integration: this is the handoff schema between analysis/codegen and runtime execution or remote replay. Risks/study notes: the `serialize()` method archives only a subset of fields visible on the class, so any omitted buffer-sizing or metadata fields will not survive `save_state()`/`load_state()` and must be treated as non-persisted state.

## `sources/bpftrace/src/run_bpftrace.cpp`
Purpose: drives execution after compilation by validating environment, binding output formatting/buffering, installing signal handlers, and invoking `BPFtrace::run()`. Important symbols/configuration: `check_privileges()` capability checks (`CAP_DAC_READ_SEARCH`, `CAP_DAC_OVERRIDE`, `CAP_BPF`, `CAP_PERFMON`, `CAP_SYS_ADMIN`), `libbpf_print`, `flushing_streambuf`, kernel minimum-version warning, named-parameter resolution, output format selection, and signal flag handlers for `SIGINT`, `SIGTERM`, and `SIGUSR1`. Dependencies: libbpf logging ABI, kernel capability headers, `BPFtrace`, output backends, symbol version helpers, and global debug/hint logging. Integration: this is the main runtime orchestration layer between prepared bytecode/resources and actual program execution/output. Risks/study notes: signal handling is intentionally minimal and flag-based, while output buffering behavior depends on `OutputBufferConfig`; privilege gating is strict and Linux-capability-specific.

## `sources/bpftrace/src/run_bpftrace.h`
Purpose: exposes the runtime entrypoints for privilege checks, libbpf logging, and full bpftrace execution. Important symbols: `libbpf_print`, `check_privileges`, and `run_bpftrace(...)` with optional output-buffer configuration. Dependencies: `bpftrace.h` and output buffer mode definitions. Integration: lightweight declaration layer used by the CLI/runtime driver code. Risks/study notes: the interface couples execution to `BPFtrace`, AST C definitions, and `BpfBytecode`, so this is the narrow seam for higher-level command wrappers.

## `sources/bpftrace/src/scopeguard.h`
Purpose: provides a simple RAII scope-exit utility and macro for deferred cleanup. Important symbols: `ScopeGuard`, `ScopeGuardExit`, `operator+`, and `SCOPE_EXIT` with line-based anonymous variable generation. Dependencies: only `std::function`. Integration: used in places like demangler cleanup to keep manual resource lifetimes localized. Risks/study notes: captures run unconditionally on destruction unless `fn_` is empty, and using `std::function` makes this convenience-oriented rather than zero-overhead.

## `sources/bpftrace/src/stdlib/CMakeLists.txt`
Purpose: builds the embedded standard library bundle by converting `.c`, `.h`, and `.bt` sources into generated headers and a `stdlib.cpp` registration unit. Important symbols/configuration: `file(GLOB_RECURSE ...)`, `add_stdlib_source`, `embed(...)`, `STDLIB_C_FILES`, `STDLIB_BT_FILES`, `STDLIB_MACROS`, and the exclusion of `stdlib.h`, public headers, and `*_test.bt` from the main source set. Dependencies: the `Embed` CMake module, libbpf headers, and `stdlib.cpp.in`. Integration: standardizes how bundled C/BPF sources and headers become embedded assets available to the compiler/runtime. Risks/study notes: globbing and regex-based macro extraction are convenient but brittle; macro discovery only scans top-level `.bt` files and the regex assumes a single-line `macro name(` signature.

## `sources/bpftrace/src/stdlib/base.bpf.c`
Purpose: supplies always-available low-level helper code for the embedded BPF-side standard library. Important symbols: weak imported kfunc `bpf_session_is_return`, wrapper `__session_is_return()`, and bytewise `__memcmp`. Dependencies: kernel/libbpf helper headers and BPF C compilation. Integration: these helpers are compiled into every script, so the file is intentionally small and generic. Risks/study notes: the weak ksym pattern makes session-return support optional at runtime, and the local `__memcmp` is simple but potentially expensive for large buffers.

## `sources/bpftrace/src/stdlib/include/__stddef_max_align_t.h`
Purpose: provides a bundled `max_align_t` definition for environments where the standard header may not be available or suitable inside the embedded include tree. Important symbols: `max_align_t` typedef variants for MSVC, Apple, and generic GCC-like targets. Dependencies: compiler/platform macros and alignment attributes. Integration: helps bundled headers compile consistently during script-side C preprocessing. Risks/study notes: alignment definitions are ABI-sensitive; this header is only safe if it tracks the target toolchain’s expectations.

## `sources/bpftrace/src/stdlib/include/asm-generic/bitsperlong.h`
Purpose: defines `__BITS_PER_LONG` and `__BITS_PER_LONG_LONG` fallback macros for generic UAPI consumers. Important symbols/configuration: compiler-macro-based width detection with a default-to-32 fallback. Dependencies: only preprocessor/compiler builtins. Integration: foundational width metadata for many subsequent Linux type/layout headers in the embedded stdlib. Risks/study notes: a wrong long-width here cascades into structure layout and type-size bugs across the include tree.

## `sources/bpftrace/src/stdlib/include/asm-generic/errno-base.h`
Purpose: provides the base POSIX errno numeric constants `EPERM` through `ERANGE`. Important symbols: the low-number `E*` macros. Dependencies: none beyond preprocessing. Integration: included by generic and arch-specific errno headers to anchor ABI error-number definitions. Risks/study notes: these values are ABI data, not just convenience macros; consumers depend on exact numeric stability.

## `sources/bpftrace/src/stdlib/include/asm-generic/errno.h`
Purpose: extends `errno-base.h` with the broader Linux/generic errno set. Important symbols: Linux-specific `E*` macros such as `ENOSYS`, networking errors, robust mutex errors, and aliases like `EWOULDBLOCK`. Dependencies: `asm-generic/errno-base.h`. Integration: part of the embedded userspace/kernel-ish header surface available to compiled scripts or extensions. Risks/study notes: some architectures override numbering, so this file is only correct where the generic table matches the target ABI.

## `sources/bpftrace/src/stdlib/include/asm-generic/fcntl.h`
Purpose: supplies generic file-control/open constants and `flock` structure definitions. Important symbols/configuration: `O_*`, `F_*`, lock constants, `f_owner_ex`, `flock`, and `flock64`, with several `#ifndef`-guarded override points. Dependencies: `linux/types.h` and `__BITS_PER_LONG`. Integration: forms the baseline fcntl ABI for embedded headers, with arch headers able to override constants or layout hooks. Risks/study notes: this file mixes pure constants and layout-relevant structs; arch mismatches here would show up as incorrect syscall/ioctl interfaces.

## `sources/bpftrace/src/stdlib/include/asm-generic/int-ll64.h`
Purpose: defines fixed-width kernel-style integer aliases using `long long` for 64-bit types. Important symbols: `__s8/__u8` through `__s64/__u64`. Dependencies: `asm/bitsperlong.h` and optional GCC `__extension__`. Integration: canonical base for many other embedded Linux type headers. Risks/study notes: these are low-level ABI typedefs; anything downstream depending on exact signedness/width inherits their correctness.

## `sources/bpftrace/src/stdlib/include/asm-generic/ioctl.h`
Purpose: implements the generic ioctl encoding/decoding macro suite. Important symbols/configuration: `_IOC_*` bit widths/shifts, `_IO/_IOR/_IOW/_IOWR`, and decode helpers like `_IOC_DIR`/`_IOC_SIZE`. Dependencies: optional arch overrides for size/dir bits and type-checking via `sizeof`. Integration: gives bundled headers the standard ioctl-number construction logic used by many Linux interfaces. Risks/study notes: arch-specific `_IOC_*BITS` differences are ABI-critical, so generic use is only valid where the target arch has not overridden them.

## `sources/bpftrace/src/stdlib/include/asm-generic/posix_types.h`
Purpose: defines generic kernel/POSIX typedefs keyed off machine word size. Important symbols: `__kernel_*` scalar types, `__kernel_size_t`, `__kernel_ssize_t`, `__kernel_fsid_t`, and time/clock-related typedefs. Dependencies: `asm/bitsperlong.h`. Integration: common type substrate for many embedded Linux headers. Risks/study notes: this header directly controls layout/signature compatibility of many structs and syscall-facing types.

## `sources/bpftrace/src/stdlib/include/asm-generic/types.h`
Purpose: simple umbrella header that selects `asm-generic/int-ll64.h` as the generic types implementation. Important symbols: the include itself. Dependencies: `asm-generic/int-ll64.h`. Integration: mirrors Linux’s `asm/types.h` indirection inside the embedded include tree. Risks/study notes: trivial by itself; correctness comes entirely from the included integer-type header.

## `sources/bpftrace/src/stdlib/include/asm/arm/bitsperlong.h`
Purpose: ARM-specific `bitsperlong` header in the embedded tree, effectively carrying the same compiler-macro fallback logic as the generic version. Important symbols: `__BITS_PER_LONG`, `__BITS_PER_LONG_LONG`. Dependencies: preprocessor builtins only. Integration: ensures `<asm/bitsperlong.h>` resolves on ARM targets without relying on host headers. Risks/study notes: width selection is ABI-critical even though the content is generic-looking.

## `sources/bpftrace/src/stdlib/include/asm/arm/byteorder.h`
Purpose: selects the correct Linux byteorder header for ARM endianness. Important symbols/configuration: `__ARMEB__` gate to `big_endian.h` vs `little_endian.h`. Dependencies: Linux byteorder headers. Integration: part of cross-arch embedded header support for BPF-side C compilation. Risks/study notes: wrong endian selection would silently corrupt all multibyte layout/bit-manipulation assumptions.

## `sources/bpftrace/src/stdlib/include/asm/arm/errno.h`
Purpose: ARM-local errno table for the embedded headers; content matches the generic Linux numbering. Important symbols: the extended `E*` defines layered on `asm-generic/errno-base.h`. Dependencies: generic base errno header. Integration: satisfies `<asm/errno.h>` includes for ARM-targeted builds. Risks/study notes: even when identical to generic today, arch-local copies can drift from upstream and must preserve exact numeric ABI.

## `sources/bpftrace/src/stdlib/include/asm/arm/fcntl.h`
Purpose: ARM-specific `fcntl` shim overriding a few `O_*` values before including the generic table. Important symbols/configuration: `O_DIRECTORY`, `O_NOFOLLOW`, `O_DIRECT`, `O_LARGEFILE`. Dependencies: `asm-generic/fcntl.h`. Integration: makes ARM’s open-flag constants visible while reusing generic structs and remaining constants. Risks/study notes: these overrides are precisely the sort of arch ABI differences that make vendored headers necessary.

## `sources/bpftrace/src/stdlib/include/asm/arm/ioctl.h`
Purpose: ARM-local ioctl macro header; content is effectively the generic implementation. Important symbols: `_IOC_*`, `_IO*` macro family. Dependencies: none beyond preprocessing. Integration: provides `<asm/ioctl.h>` resolution for ARM without needing a host sysroot. Risks/study notes: arch-local duplication means future upstream ioctl-bit changes would need manual sync.

## `sources/bpftrace/src/stdlib/include/asm/arm/posix_types.h`
Purpose: ARM overrides select kernel typedef widths before deferring to generic POSIX types. Important symbols/configuration: `__kernel_mode_t`, `__kernel_ipc_pid_t`, `__kernel_uid_t`, `__kernel_old_dev_t`. Dependencies: `asm-generic/posix_types.h`. Integration: keeps ARM userspace/kernel-ish typedefs ABI-aligned in the embedded include set. Risks/study notes: these overrides alter struct layouts transitively, so they are more significant than the small file size suggests.

## `sources/bpftrace/src/stdlib/include/asm/arm/rwonce.h`
Purpose: provides READ/WRITE-once compiler-barrier-style access macros and nocheck helpers for ARM via a generic implementation. Important symbols: `READ_ONCE`, `WRITE_ONCE`, `READ_ONCE_NOCHECK`, `compiletime_assert_rwonce_type`, `read_word_at_a_time`. Dependencies: Linux compiler/KASAN/KCSAN headers. Integration: available to embedded sources that need kernel-style single-access semantics. Risks/study notes: this is about compiler behavior, not full memory ordering; misuse can look correct while still being race-prone.

## `sources/bpftrace/src/stdlib/include/asm/arm/swab.h`
Purpose: ARM byte-swap helper header with an optimized inline `__arch_swab32`. Important symbols/configuration: `__SWAB_64_THRU_32__` gating and the `__arch_swab32` implementation using ARM instructions or bit-twiddling fallback. Dependencies: `linux/compiler.h`, `linux/types.h`, ARM codegen assumptions. Integration: supports architecture-specific endian helpers in embedded C code. Risks/study notes: inline asm and constant/non-constant branching make this one of the more codeful vendored headers.

## `sources/bpftrace/src/stdlib/include/asm/arm/types.h`
Purpose: ARM-specific types shim that tweaks GCC builtin typedef macros to keep `stdint.h` and kernel headers compatible under freestanding compilation. Important symbols/configuration: overrides of `__INT32_TYPE__`, `__UINT32_TYPE__`, and `__UINTPTR_TYPE__`. Dependencies: `asm-generic/int-ll64.h` and compiler predefined macros. Integration: this is an ABI/toolchain compatibility patch, not just a typedef aggregator. Risks/study notes: the header exists because ARM toolchain environments disagree on exact typedef origins, so it is a subtle but important build-stability piece.

## `sources/bpftrace/src/stdlib/include/asm/arm64/bitsperlong.h`
Purpose: hardcodes AArch64 long width to 64 and then includes the generic helper. Important symbols: `__BITS_PER_LONG 64`. Dependencies: `asm-generic/bitsperlong.h`. Integration: guarantees 64-bit width assumptions for arm64-targeted embedded compilation. Risks/study notes: simple but layout-critical.

## `sources/bpftrace/src/stdlib/include/asm/arm64/byteorder.h`
Purpose: selects big- vs little-endian byteorder support for arm64. Important symbols/configuration: `__AARCH64EB__` switch to the correct Linux byteorder header. Dependencies: Linux byteorder headers. Integration: supports endian-correct compilation of bundled headers/sources for arm64. Risks/study notes: endian selection errors would be systemic.

## `sources/bpftrace/src/stdlib/include/asm/arm64/errno.h`
Purpose: arm64-local errno header; numerically it mirrors generic Linux errno definitions. Important symbols: `E*` macro table layered on `asm-generic/errno-base.h`. Dependencies: generic base errno header. Integration: provides the arch include path expected by some sources. Risks/study notes: arch-local duplication still carries sync risk even when values match generic today.

## `sources/bpftrace/src/stdlib/include/asm/arm64/fcntl.h`
Purpose: arm64 fcntl shim that overrides a few `O_*` values for compat support before including the generic definitions. Important symbols/configuration: `O_DIRECTORY`, `O_NOFOLLOW`, `O_DIRECT`, `O_LARGEFILE`. Dependencies: `asm-generic/fcntl.h`. Integration: ensures `<asm/fcntl.h>` resolves with arm64-specific flag values. Risks/study notes: these constants participate directly in syscall ABI, so copy drift matters.

## `sources/bpftrace/src/stdlib/include/asm/arm64/ioctl.h`
Purpose: arm64-local copy of the generic ioctl encoding macros. Important symbols: `_IOC_*`, `_IO*` helper family. Dependencies: preprocessor only. Integration: allows embedded sources to include `<asm/ioctl.h>` without an external sysroot. Risks/study notes: like other copied arch headers, correctness depends on staying aligned with upstream ABI expectations.

## `sources/bpftrace/src/stdlib/include/asm/arm64/posix_types.h`
Purpose: arm64 overrides old uid/gid typedefs and then includes generic POSIX kernel types. Important symbols/configuration: `__kernel_old_uid_t`, `__kernel_old_gid_t`. Dependencies: `asm-generic/posix_types.h`. Integration: preserves arm64’s expected legacy typedefs in the embedded header set. Risks/study notes: legacy typedef choices can affect binary compatibility of older structs/APIs.

## `sources/bpftrace/src/stdlib/include/asm/arm64/rwonce.h`
Purpose: arm64-local copy of the generic READ/WRITE-once helpers. Important symbols: `READ_ONCE`, `WRITE_ONCE`, `READ_ONCE_NOCHECK`, `read_word_at_a_time`. Dependencies: Linux compiler/KASAN/KCSAN support headers. Integration: makes kernel-style access macros available under `<asm/rwonce.h>`. Risks/study notes: semantics are subtle and mostly about compiler instrumentation/optimization boundaries.

## `sources/bpftrace/src/stdlib/include/asm/arm64/swab.h`
Purpose: arm64 swab helper header, mainly exposing `__SWAB_64_THRU_32__` logic only when building 32-bit userspace/kernel combinations. Important symbols/configuration: `__BITS_PER_LONG`-guarded `__SWAB_64_THRU_32__`. Dependencies: `asm/bitsperlong.h`. Integration: fits Linux’s arch-specific swab include pattern. Risks/study notes: on true arm64 this file is mostly configuration glue rather than active code.

## `sources/bpftrace/src/stdlib/include/asm/arm64/types.h`
Purpose: arm64 types umbrella, delegating to generic `int-ll64` definitions. Important symbols: included integer typedef base. Dependencies: `asm-generic/int-ll64.h`. Integration: provides `<asm/types.h>` resolution for arm64-targeted compilation. Risks/study notes: minimal file; correctness is inherited.

## `sources/bpftrace/src/stdlib/include/asm/loongarch/bitsperlong.h`
Purpose: LoongArch-local `bitsperlong` header with the same fallback logic as the generic version. Important symbols: `__BITS_PER_LONG`, `__BITS_PER_LONG_LONG`. Dependencies: compiler builtins only. Integration: serves `<asm/bitsperlong.h>` for LoongArch in the embedded include tree. Risks/study notes: width mismatches would ripple across all included ABI types.

## `sources/bpftrace/src/stdlib/include/asm/loongarch/byteorder.h`
Purpose: fixes LoongArch to little-endian byteorder in the embedded headers. Important symbols: include of `linux/byteorder/little_endian.h`. Dependencies: Linux byteorder support. Integration: establishes endian assumptions for LoongArch-targeted bundled code. Risks/study notes: this is simple but foundational.

## `sources/bpftrace/src/stdlib/include/asm/loongarch/errno.h`
Purpose: LoongArch-local errno table; content matches the generic Linux numbering. Important symbols: extended `E*` defines on top of `asm-generic/errno-base.h`. Dependencies: generic errno base. Integration: supplies `<asm/errno.h>` for LoongArch without depending on host headers. Risks/study notes: numeric consistency matters more than code complexity here.

## `sources/bpftrace/src/stdlib/include/asm/loongarch/fcntl.h`
Purpose: full LoongArch-local copy of generic `fcntl` constants and structs rather than a thin include wrapper. Important symbols: `O_*`, `F_*`, `flock`, `flock64`, lock constants, and `f_owner_ex`. Dependencies: `linux/types.h` and `__BITS_PER_LONG`. Integration: gives the embedded include tree a self-contained LoongArch fcntl ABI. Risks/study notes: because this duplicates generic content inline, it has a higher drift/sync burden.

## `sources/bpftrace/src/stdlib/include/asm/loongarch/ioctl.h`
Purpose: LoongArch-local copy of the generic ioctl encoding header. Important symbols: `_IOC_*` and `_IO*` macros. Dependencies: preprocessing only. Integration: resolves `<asm/ioctl.h>` for LoongArch builds in the embedded environment. Risks/study notes: copy maintenance is the main concern.

## `sources/bpftrace/src/stdlib/include/asm/loongarch/posix_types.h`
Purpose: LoongArch-local copy of generic POSIX kernel typedefs. Important symbols: `__kernel_*` type family, size/ptrdiff selection via `__BITS_PER_LONG`. Dependencies: `asm/bitsperlong.h`. Integration: provides a complete `<asm/posix_types.h>` path for LoongArch. Risks/study notes: duplicated type headers are easy to overlook but directly affect layout and syscall-facing types.

## `sources/bpftrace/src/stdlib/include/asm/loongarch/rwonce.h`
Purpose: LoongArch-local copy of generic READ/WRITE-once helper macros. Important symbols: `READ_ONCE`, `WRITE_ONCE`, `READ_ONCE_NOCHECK`, instrumentation-aware helpers. Dependencies: Linux compiler/KASAN/KCSAN headers. Integration: kernel-style access semantics for LoongArch-targeted embedded code. Risks/study notes: same semantic caveats as other `rwonce` copies, plus sync burden.

## `sources/bpftrace/src/stdlib/include/asm/loongarch/swab.h`
Purpose: LoongArch-local copy of the generic swab configuration header. Important symbols/configuration: `__SWAB_64_THRU_32__` enablement when `__BITS_PER_LONG == 32`. Dependencies: `asm/bitsperlong.h`. Integration: supports arch-specific endian helper inclusion. Risks/study notes: mostly configuration glue; correctness depends on width detection.

## `sources/bpftrace/src/stdlib/include/asm/loongarch/types.h`
Purpose: LoongArch types umbrella that delegates to generic `int-ll64` typedefs. Important symbols: included integer base types. Dependencies: `asm-generic/int-ll64.h`. Integration: resolves `<asm/types.h>` for LoongArch inside the embedded header set. Risks/study notes: trivial but foundational.

## `sources/bpftrace/src/stdlib/include/asm/mips/bitsperlong.h`
Purpose: MIPS width header tying `__BITS_PER_LONG` to `_MIPS_SZLONG`. Important symbols/configuration: `_MIPS_SZLONG` passthrough plus generic fallback include. Dependencies: `asm-generic/bitsperlong.h` and MIPS toolchain macros. Integration: captures a real arch-specific width rule rather than compiler autodetection. Risks/study notes: MIPS has multiple ABIs, so using `_MIPS_SZLONG` is essential for correctness.

## `sources/bpftrace/src/stdlib/include/asm/mips/byteorder.h`
Purpose: selects MIPS byteorder support based on explicit endian macros and errors if neither is defined. Important symbols/configuration: `__MIPSEB__`, `__MIPSEL__`, and the `#error` fallback. Dependencies: Linux byteorder headers. Integration: prevents ambiguous MIPS endianness in embedded compilation. Risks/study notes: the hard `#error` is deliberate because MIPS endian ambiguity cannot be tolerated.

## `sources/bpftrace/src/stdlib/include/asm/mips/errno.h`
Purpose: provides MIPS ABI-specific errno numbering, which diverges materially from generic Linux after the base range. Important symbols: the MIPS-specific `E*` values and `EDQUOT 1133`. Dependencies: `asm-generic/errno-base.h`. Integration: this is a concrete example of why arch-specific vendored headers are needed for ABI-accurate constants. Risks/study notes: do not assume generic Linux errno numbers when targeting MIPS; this file is numerically special.

## `sources/bpftrace/src/stdlib/include/asm/mips/fcntl.h`
Purpose: MIPS-specific `fcntl` constants and layout hooks layered on the generic header. Important symbols/configuration: MIPS `O_*` values, `_MIPS_SIM`/`_MIPS_SIM_ABI64` handling, `__ARCH_FLOCK_EXTRA_SYSID`, and `__ARCH_FLOCK_PAD`. Dependencies: `asm/sgidefs.h`, `asm-generic/fcntl.h`, and `__BITS_PER_LONG`. Integration: preserves MIPS ABI differences while reusing generic structure definitions where possible. Risks/study notes: the flock padding/sysid hooks make this layout-sensitive, not just constant-sensitive.

## `sources/bpftrace/src/stdlib/include/asm/mips/ioctl.h`
Purpose: overrides ioctl bit allocation for MIPS before including the generic encoding macros. Important symbols/configuration: `_IOC_SIZEBITS 13`, `_IOC_DIRBITS 3`, and non-generic `_IOC_NONE/_IOC_READ/_IOC_WRITE` values. Dependencies: `asm-generic/ioctl.h`. Integration: defines MIPS-specific ioctl number ABI. Risks/study notes: ioctl encodings are architecture-specific binary interfaces; these overrides materially change request numbers.

## `sources/bpftrace/src/stdlib/include/asm/mips/posix_types.h`
Purpose: MIPS overrides `__kernel_daddr_t` and then imports generic POSIX kernel typedefs. Important symbols/configuration: `__kernel_daddr_t` plus dependence on `asm/sgidefs.h`. Dependencies: `asm-generic/posix_types.h`. Integration: small arch hook for MIPS type compatibility. Risks/study notes: despite the tiny diff, such overrides can affect struct field layout and syscall wrappers.

## `sources/bpftrace/src/stdlib/include/asm/mips/rwonce.h`
Purpose: MIPS-local copy of the generic READ/WRITE-once helper header. Important symbols: `READ_ONCE`, `WRITE_ONCE`, nocheck helpers, and compile-time size assertions. Dependencies: Linux compiler/KASAN/KCSAN headers. Integration: provides `<asm/rwonce.h>` under MIPS in the embedded include set. Risks/study notes: semantics remain compiler-barrier oriented; synchronization correctness is still the caller’s job.

## `sources/bpftrace/src/stdlib/include/asm/mips/swab.h`
Purpose: MIPS byte-swap helper header with optimized inline asm for 16-, 32-, and some 64-bit swaps. Important symbols/configuration: `__SWAB_64_THRU_32__`, `__arch_swab16`, `__arch_swab32`, `__arch_swab64`, and ISA guards around `wsbh`, `rotr`, `dsbh`, `dshd`. Dependencies: Linux compiler/types headers and MIPS ISA feature macros. Integration: one of the more architecture-specific code headers in the embedded tree. Risks/study notes: correctness depends on ISA guards and assembler support; this is performance- and ABI-aware low-level code.

## `sources/bpftrace/src/stdlib/include/asm/mips/types.h`
Purpose: selects between `int-l64.h` and `int-ll64.h` for MIPS userspace depending on ABI and `__SANE_USERSPACE_TYPES__`. Important symbols/configuration: `_MIPS_SZLONG`, `__SANE_USERSPACE_TYPES__`, and the chosen integer-type include. Dependencies: MIPS ABI macros and generic integer headers. Integration: MIPS needs more nuanced type selection than most other arches, and this header captures that policy. Risks/study notes: type-family selection here can change the meaning of standard-width aliases for consumers.

## `sources/bpftrace/src/stdlib/include/asm/powerpc/bitsperlong.h`
Purpose: sets PowerPC long width based on `__powerpc64__` and then includes generic helpers. Important symbols/configuration: 32- vs 64-bit `__BITS_PER_LONG`. Dependencies: `asm-generic/bitsperlong.h`. Integration: basic ABI-width selector for PowerPC embedded headers. Risks/study notes: straightforward but layout-critical.

## `sources/bpftrace/src/stdlib/include/asm/powerpc/byteorder.h`
Purpose: chooses PowerPC byteorder support using `__LITTLE_ENDIAN__`. Important symbols/configuration: include of little- vs big-endian Linux byteorder headers. Dependencies: Linux byteorder headers. Integration: enables endian-correct bundled header behavior for PowerPC. Risks/study notes: PowerPC exists in both endian modes, so this selection is essential.

## `sources/bpftrace/src/stdlib/include/asm/powerpc/errno.h`
Purpose: PowerPC errno shim that includes the generic table but forces `EDEADLOCK` to `58`. Important symbols/configuration: `#undef EDEADLOCK` / redefine sequence. Dependencies: `asm-generic/errno.h`. Integration: demonstrates an arch header that mostly reuses generic content but patches a specific ABI value. Risks/study notes: the single-value override is easy to miss but exactly the kind of detail that matters for binary compatibility.

## `sources/bpftrace/src/stdlib/include/asm/powerpc/fcntl.h`
Purpose: PowerPC `fcntl` shim overriding several `O_*` flags before using the generic definitions. Important symbols/configuration: `O_DIRECTORY`, `O_NOFOLLOW`, `O_LARGEFILE`, `O_DIRECT`. Dependencies: `asm-generic/fcntl.h`. Integration: provides PowerPC-specific flag values with generic structs/constants layered underneath. Risks/study notes: copied flag values must stay aligned with the target ABI.

## `sources/bpftrace/src/stdlib/include/asm/powerpc/ioctl.h`
Purpose: PowerPC ioctl header overriding bit widths and direction values before importing generic logic. Important symbols/configuration: `_IOC_SIZEBITS 13`, `_IOC_DIRBITS 3`, `_IOC_NONE 1U`, `_IOC_READ 2U`, `_IOC_WRITE 4U`. Dependencies: `asm-generic/ioctl.h`. Integration: defines PowerPC request-number encoding rules. Risks/study notes: ioctl-number generation is binary-interface territory, so these preprocessor constants are high-impact.

## `sources/bpftrace/src/stdlib/include/asm/powerpc/posix_types.h`
Purpose: PowerPC overrides either `__kernel_old_dev_t` on 64-bit or `__kernel_ipc_pid_t` on 32-bit before including generic POSIX types. Important symbols/configuration: `__powerpc64__` split. Dependencies: `asm-generic/posix_types.h`. Integration: small but necessary PowerPC ABI adjustment point in the embedded header set. Risks/study notes: arch-conditional typedef overrides like this can quietly affect structure and syscall compatibility.
