## `sources/systemtap/runtime/pmap-gen.c`
Template included via `map-gen.c` to emit typed per-CPU map (`PMAP`) helpers for different key arities and value/stat types. Key symbols are `KEYSYM(...)`-generated functions for compare/copy/update/new/set/add/get/agg/del, driven by macros like `KEY_ARITY`, `KEYn_TYPE`, `VALUE_TYPE`, `MAP_COPY_VAL`, `MAP_GET_CPU`, `ALLKEYS(D)`, and histogram/stat flags (`KEY_MAPENTRIES`, `KEY_HIST_TYPE`, `STAT_OP_*`). It depends on the surrounding map runtime to provide node layouts, hash/equality macros, per-CPU map access, and aggregation helpers; integration role is “typed façade over generic map machinery.” Risks: macro-heavy expansion is brittle, `_stp_pmap_get()` mutates/clears aggregate state while scanning CPUs, and the variadic constructor silently warns on unknown tags instead of failing hard.

## `sources/systemtap/runtime/print.c`
Thin dispatcher that selects `linux/print.c` or `dyninst/print.c` by build target macro. Its role is to give the rest of runtime code a stable include point for print implementation without duplicating call sites. Dependency surface is just `__KERNEL__`/`__DYNINST__`; risk is compile-time only, with no fallback if neither environment macro is set.

## `sources/systemtap/runtime/print.h`
Common print API declaration header for the runtime log buffer and flush path. Important symbols are lock helpers (`_stp_print_trylock_irqsave`, `_stp_print_unlock_irqrestore`), lifecycle (`_stp_print_init`, `_stp_print_cleanup`), buffer reservation, and emitters (`_stp_printf`, `_stp_print`, `_stp_print_flush`), plus `vsprintf.h`. Integration-wise, many runtime subsystems assume this API exists and that printing happens with IRQs disabled; main risk is that these are only prototypes, so correctness depends on the platform-specific `print.c`.

## `sources/systemtap/runtime/print_flush.c`
Implements `__stp_print_flush(struct _stp_log *log)`, which frames buffered text as `_stp_trace` PDUs and pushes it through transport reservation/commit callbacks. Dependencies are transport APIs (`_stp_data_write_reserve`, `_stp_data_write_commit`, `_stp_data_entry_data`), tracing metadata (`STAP_TRACE_MAGIC`, `_stp_seq_inc`), and `_stp_transport_failures`. Integration role is the final bridge from per-probe print buffering to transport output; risks are partial-message truncation when later reserves fail, reliance on receiver resynchronization after framing loss, and `no_flush` mode silently marking buffers full instead of sending.

## `sources/systemtap/runtime/probe_lock.h`
Another environment selector header, dispatching to `linux/probe_lock.h` or `dyninst/probe_lock.h`. It centralizes probe-lock ABI differences behind one include. Risk is minimal but there is no generic fallback path.

## `sources/systemtap/runtime/proc_fs_compatibility.h`
Kernel compatibility shim for older `/proc` APIs where `struct proc_dir_entry` is not opaque. It backfills `proc_set_user`, `proc_remove`, `proc_create_data`, and `PDE_DATA`, gated by config probes such as `STAPCONF_PDE_DATA`, `STAPCONF_LINUX_UIDGID_H`, and `STAPCONF_PROC_CREATE_DATA`. Integration role is keeping procfs-related runtime code source-compatible across kernel eras; risks include direct field access into legacy `proc_dir_entry`, a simplified `proc_remove()` semantics note, and refcount assumptions via `LAST_ENTRY_COUNT`.

## `sources/systemtap/runtime/procfs-probes.c`
Implements runtime support for procfs-backed probes with serialized open/read/write behavior around `struct stap_procfs_probe`. Important symbols are `_stp_proc_open_file`, `_stp_proc_release_file`, `_stp_proc_read_file`, `_stp_proc_write_file`, `_stp_proc_fops`, and struct fields like `read_probe`, `write_probes`, `buffer`, `needs_fill`, `opencount`, `waitq`, and `lock`. It depends on procfs compatibility macros, kernel file APIs, and external helpers `_stp_proc_fill_read_buffer`/`_stp_process_write_buffer`; integration role is the file-ops adapter between `/proc` I/O and probe execution. Risks: `_stp_proc_open_file` always returns `0` even when `res` became an error, write handling temporarily increments the `write_probes` pointer in place, and only one opener is allowed at a time.

## `sources/systemtap/runtime/procfs-probes.h`
Defines the small `_stp_procfs_data` buffer descriptor and default `STP_PROCFS_BUFSIZE`. The comment notes this struct “really should go here,” implying translation-order coupling elsewhere. Integration role is shared ABI between procfs write/read plumbing and generated probe code; risk is low, mainly that buffer sizing inherits `MAXSTRINGLEN`.

## `sources/systemtap/runtime/procfs.c`
Creates and tears down procfs command channels under a module directory, with optional legacy support for slash-separated subdirectories. Key pieces are `_stp_create_procfs`, `_stp_close_procfs`, `_stp_pde[]`, `_stp_num_pde`, `_stp_procfs_lookup`, and compile-time gating on path lookup/procfs API feature macros. It depends on kernel namei/proc APIs plus compatibility shims and uid/gid helpers; integration role is global procfs object lifecycle for the runtime. Risks: mutating `path` in place when splitting on `'/'`, silent success when `proc_create_data()` returns `NULL` because entry “already created,” and fixed-capacity tracking via `STP_MAX_PROCFS_FILES`.

## `sources/systemtap/runtime/ptrace_compatibility.h`
Compatibility header for kernels lacking `arch_has_single_step()` / `arch_has_block_step()`. It includes `<linux/tracehook.h>` when needed and synthesizes the macros from `ARCH_HAS_SINGLE_STEP` / `ARCH_HAS_BLOCK_STEP`. Integration role is making ptrace/probing code compile across old kernels; risk is modest because unsupported platforms collapse to constant `0`, potentially disabling features silently.

## `sources/systemtap/runtime/regs.c`
Provides architecture-sensitive register helpers and x86 argument-fetch logic layered on top of platform-specific `linux/regs.c` or `dyninst/regs.c`. Important symbols are `_stp_get_sp`, `__stp_sign_extend{8,16,32}`, `_stp_get_arg32_by_number`, `_stp_get_arg64_by_number`, and register-access macros like `EREG`, `RREG`, `user_mode`, `ERREG`. Its integration role is decoding call arguments and stack/register state for probes; risks are ABI sensitivity, reliance on exact calling conventions (`regparm`, x86-64 argument registers), and pointer-cast sign-extension helpers that assume expected integer layout.

## `sources/systemtap/runtime/regs.h`
Cross-architecture register naming/selection macros for `pt_regs`, including `REG_IP`, `REG_SP`, `REG_FP`, optional `REG_LINK`, and `SET_REG_IP`. It covers x86, ia64, powerpc, arm/aarch64, mips, riscv, and s390 variants, with an `#error` for unsupported architectures and a prototype for `_stp_print_regs`. Integration role is the common register ABI abstraction used by stack tracing and probe context code; main study point is that some architectures need masking or composite IP calculations rather than plain field reads.

## `sources/systemtap/runtime/runtime.h`
Top-level runtime header declaring context-management entry points before pulling in target-specific runtime headers. Key items are `_stp_runtime_contexts_alloc/free`, `_stp_runtime_get_data_index`, context getters/putters, `addr-map.h`, environment dispatch to `linux/runtime.h` or `dyninst/runtime.h`, and the compatibility definition of `__counted_by`. Integration role is umbrella runtime API plus compiler/UBSAN compatibility; risk is mostly build-configuration coupling.

## `sources/systemtap/runtime/runtime_context.h`
Late-include header for code that must appear after the runtime `context` struct definition. It includes environment-specific `runtime_context.h`, then forcibly includes `print.c` before `io.c`, with an explicit ordering comment. Integration role is translation-unit assembly rather than normal API definition; risk is strong include-order dependence and unusual `.c`-from-header composition.

## `sources/systemtap/runtime/runtime_defines.h`
Defines runtime-wide constants and enums that do not depend on session variables, after selecting target-specific `runtime_defines.h`. Important configuration includes `MAXSTRINGLEN` (32-bit vs 64-bit), limits like `MAXACTION`, `MAXMAPENTRIES`, overload controls (`STP_OVERLOAD_*`, `STP_OVERLOAD`), and `enum stp_probe_type`. Integration role is shared compile-time contract between translator output and runtime; risks are pervasive macro overrides and behavior changes when overload limiting is suppressed.

## `sources/systemtap/runtime/softfloat.c`
Large embedded SoftFloat 3e implementation plus SystemTap-specific wrappers for string conversion and some portability adjustments. Major symbols include thread-local floating-point state (`softfloat_roundingMode`, `softfloat_exceptionFlags`, etc.), IEEE helpers (`softfloat_roundPackToF64`, `softfloat_mulAddF64`, `f64_*`, `f32_to_f64`), integer/string conversions (`i64_to_f64`, `f64_to_i64`, `f64_to_str`, `str_to_f64`), and fallback multiword primitives compiled when macros do not provide inlines. It depends on the local SoftFloat headers plus kernel/libc-adjacent helpers like `strlcat`, `isdigit`; integration role is software FP support where native FP use is unsuitable. Risks: extensive numeric edge-case surface, duplicated/fallback primitive definitions selected by preprocessor state, `f64_to_str` only emits positive exponent notation and uses simplistic rounding, and `str_to_f64` parses by repeated multiply/divide loops rather than a hardened decimal algorithm.

## `sources/systemtap/runtime/softfloat.h`
Public header for the embedded SoftFloat subset used by the runtime. It exports thread-local FP mode/flag variables, rounding/tininess/exception enums, conversion APIs, double-precision arithmetic/comparison functions, and `f32_to_f64`. Integration role is the stable front door for SystemTap code that needs deterministic software floating point; risk is that only a subset of SoftFloat is surfaced, so internal assumptions from `softfloat.c` matter.

## `sources/systemtap/runtime/softfloat/internals.h`
Internal SoftFloat declarations/macros for unpacking/packing 32/64-bit FP encodings and selecting mul-add behavior. Important items are `union ui32_f32`, `union ui64_f64`, `sign/exp/frac/pack` macros, `struct exp16_sig32/64`, and prototypes for core rounding/normalization functions. Integration role is the private ABI between `softfloat.c` and primitive helpers; risk is heavy macro use and dual paths for `SOFTFLOAT_FAST_INT64`.

## `sources/systemtap/runtime/softfloat/opt-GCC.h`
GCC-oriented optimization header that defines fast integer typedefs/macros and optional inline builtins for CLZ and `__int128` multiplication helpers when `INLINE`, `SOFTFLOAT_BUILTIN_CLZ`, or `SOFTFLOAT_INTRINSIC_INT128` are enabled. Integration role is performance specialization behind SoftFloat’s generic interfaces. Study note: in this tree `platform.h` enables CLZ but comments out intrinsic int128, so many arithmetic fallbacks remain active.

## `sources/systemtap/runtime/softfloat/platform.h`
Platform tuning header for Linux x86_64 SoftFloat builds. It fixes `LITTLEENDIAN`, defines `INLINE`, enables `SOFTFLOAT_BUILTIN_CLZ`, and includes `opt-GCC.h`; `SOFTFLOAT_INTRINSIC_INT128` is deliberately commented out. Integration role is selecting endian/layout and optimization knobs for the whole SoftFloat subtree; risk is portability if reused outside the intended target.

## `sources/systemtap/runtime/softfloat/primitiveTypes.h`
Defines endian-sensitive multiword integer structs and indexing macros used by SoftFloat’s manual big-integer routines. Important configuration is `LITTLEENDIAN` and optional `SOFTFLOAT_FAST_INT64`, which control layout of `struct uint128`, `struct uint64_extra`, and macros like `indexWord`, `indexMultiwordHi`, `wordIncr`. Integration role is foundational ABI for all multiword primitive math; any endian mismatch here would corrupt most FP operations.

## `sources/systemtap/runtime/softfloat/primitives.h`
Declares low-level shift/jam, reciprocal approximation, multiply, negate, add, and subtract primitives for multiword arithmetic, with some inline definitions at higher `INLINE_LEVEL`s. Dependencies are `primitiveTypes.h` and preprocessor feature macros that decide whether functions are declared or macro/inline provided. Integration role is the shared primitive contract consumed by `softfloat.c`; risk is configuration sensitivity, since missing/extra macro definitions change which bodies must exist.

## `sources/systemtap/runtime/softfloat/softfloat_types.h`
Defines the raw storage types for 16/32/64/128-bit floats as integer-backed structs and the memory layout for 80-bit extended format. Integration role is ABI definition only: SoftFloat operates on these wrappers rather than native C `float`/`double`. Study note: `float64_t` is a struct with a `uint64_t v`, so code frequently reinterprets it through unions rather than relying on native FP semantics.

## `sources/systemtap/runtime/softfloat/specialize.h`
Supplies SoftFloat policy constants and NaN/overflow specialization for this build: default tininess mode, integer-overflow return values, `struct commonNaN`, default NaN payloads, signaling-NaN detectors, and NaN conversion/propagation prototypes. Integration role is defining architecture-independent exception/result policy for conversions and NaN handling. Risk is low, though `defaultNaNF64UI` is duplicated in the header.

## `sources/systemtap/runtime/stack-arm.c`
ARM-specific kernel stack printer that reconstructs call sites from frame-pointer chains and a runtime-measured `STR pc` offset. Key symbols are `find_str_pc_offset()` and `__stp_stack_print`, which inspect saved frame layout and adjust for prologue patterns like `stmfd sp!, {..., fp, ip, lr, pc}`. Integration role is the non-DWARF fallback/backtrace path for ARM; risks are dependence on `CONFIG_FRAME_POINTER`, fragile instruction-pattern heuristics, and architectural assumptions about prologue forms.

## `sources/systemtap/runtime/stack-ia64.c`
IA-64 stack printer built on the kernel unwinder. `__stp_show_stack_sym` walks `unw_frame_info`, skipping until it reaches the current `REG_IP(regs)`, and `__stp_stack_print` seeds the walk via `unw_init_running`. Integration role is arch-specific fallback stack output; risk is limited control over `levels` and reliance on unwinder behavior rather than explicit frame bounds.

## `sources/systemtap/runtime/stack-mips.c`
Stub implementation of `__stp_stack_print` for MIPS. It currently does nothing and is explicitly marked TODO. Integration implication is that MIPS fallback stack printing is effectively absent in this visible code.

## `sources/systemtap/runtime/stack-s390.c`
s390-specific stack walker that follows backchains through `struct stack_frame`, detects interrupt frames, and prints IP/SP pairs when verbose. Important symbols are `__stp_show_stack`, `__stp_stack_print`, `PSW_ADDR_INSN`, `S390_lowcore` / `get_lowcore()`, and async/thread stack bounds. Integration role is architecture fallback stack unwinding when generic/DWARF paths are not used; risks are manual stack-bound reasoning, comments noting some code is untested, and dependence on kernel lowcore layout compatibility.

## `sources/systemtap/runtime/stack.c`
Core stack-trace subsystem covering kernel/user unwinding, fallback stacktrace APIs, caching, and stringification helpers. Important pieces are `_stp_init_stack`, `_stp_stack_print_fallback`, `_stp_get_uregs`, `_stp_stack_{kernel,user}_{get,print,sprint}`, per-context unwind caches (`uwcache_*`), architecture includes (`stack-*.c`), and optional DWARF-based `unwind()` logic guarded by many `STAPCONF_*`/`STP_USE_DWARF_UNWINDER` macros. It depends on `sym.c`, `regs.h`, kernel stacktrace/unwind APIs, probe type enums, and context structure details; integration role is translating raw probe register state into kernel and user backtraces. Risks: very high configuration complexity, mixed precise/inexact fallback behavior, cache invalidation subtleties when recovering user regs from kernel unwinds, and architecture-specific gaps when DWARF unwinding is unavailable.

## `sources/systemtap/runtime/stat-common.c`
Shared histogram/statistics helpers used by stat and map aggregation code. Key functions are `_stp_stat_calc_buckets`, `_stp_bucket_to_val`, `_stp_val_to_bucket`, `_stp_stat_print_histogram_buf`, `_stp_stat_print_histogram`, and `__stp_stat_add`, with macros such as `HIST_WIDTH`, `HIST_ELISION`, `HIST_LOG_BUCKET0`, and `STP_MAX_BUCKETS`. Integration role is the common numeric core for count/sum/min/max/variance and histogram bucket math; risks include integer edge cases around bucket sizing and scaling, and the linear-histogram switch in `__stp_stat_add` intentionally falls through to `default`.

## `sources/systemtap/runtime/stat.c`
Implements `Stat` lifecycle and per-CPU aggregation on top of `stat-common.c`. Important symbols are `_stp_stat_init` (variadic tag parser for histogram/stat-op setup), `_stp_stat_add`, `_stp_stat_get`, `_stp_stat_clear`, `_stp_stat_del`, plus runtime hooks like `_stp_stat_alloc`, `_stp_stat_per_cpu_ptr`, `STAT_LOCK`, and `for_each_possible_cpu`. Integration role is global/per-CPU statistical state used by translated scripts; risks are tag-driven constructor misuse, reading while probes are active yielding approximate results, and variance aggregation assuming nonzero counts (`agg->count - 1`) with no explicit zero-count guard visible here.

## `sources/systemtap/runtime/stat.h`
Defines the public stat/histogram data structures, operation flags, and histogram enums used by both runtime and translator-generated code. Key items are `STAT_OP_*`, `KEY_MAPENTRIES` / `KEY_STAT_WRAP` / `KEY_HIST_TYPE`, `struct stat_data` with flexible `histogram[]`, and `struct _Hist`. Integration role is the ABI contract for stats storage and tagged configuration; study note: kernel/dyninst-specific `stat_runtime.h` supplies the actual `Stat` wrapper and allocation/locking implementation.

## `sources/systemtap/runtime/stp_helper_lock.h`
Compatibility layer that abstracts regular spin/rw locks versus raw locks for PREEMPT_RT kernels, plus NMI-safe spinlock wrappers. Important symbols are `stp_nmi_spin_lock_irqsave`, `stp_nmi_spin_unlock_irqrestore`, `stp_spinlock_t`, `stp_rwlock_t`, `STP_DEFINE_*LOCK`, and `STAP_SPIN_TRYLOCK_MAX_COUNT`. Integration role is providing one lock API the rest of runtime code can use across RT and non-RT kernels; risks are bounded busy-spin behavior in NMI context and semantics differences when rwlocks collapse to raw spinlocks on RT.

## `sources/systemtap/runtime/stp_string.c`
String/UTF helpers plus printf-to-buffer wrappers for the runtime. Important functions are `_stp_snprintf`, `_stp_vscnprintf`, `_stp_decode_utf8`, `_stp_text_str`, and `_stp_convert_utf32`; dependencies include `_stp_vsnprintf`, `_stp_deref_nofault`, `MAXSTRINGLEN`, `strlcpy`, character classification helpers, and address-space selectors (`STP_USER_DS` / `STP_KERNEL_DS`). Integration role is safe-ish formatting and escaping of user/kernel strings for probe output. Risks: truncation logic is complex, UTF-8 validation is intentionally conservative/verbatim on malformed sequences, and faults during dereference degrade to `"<unknown>"`.

## `sources/systemtap/runtime/stp_string.h`
Small companion header with octal/hex digit macros and the `_stp_text_str` prototype. Integration role is exposing the escaping routine to the rest of runtime code. Risk is negligible; study note is that implementation details like UTF-8 decoding live entirely in the `.c`.

## `sources/systemtap/runtime/stp_task_work.c`
Wraps kernel `task_work` APIs with compatibility shims, symbol lookup for unexported functions, and reference accounting to prevent module unload while callbacks are pending. Key symbols are `stp_task_work_init/exit`, `stp_task_work_add`, `stp_task_work_cancel`, `stp_task_work_func_done`, `stp_task_work_callbacks`, and the export/rename compatibility macros around `task_work_add` and `TASK_WORK_CANCEL_FN`. Integration role is safe deferred callback scheduling from probes/runtime code into task context. Risks: reliance on `kallsyms_lookup_name` when symbols are not exported, strict requirement that callbacks call `stp_task_work_func_done()`, and unload safety depending on atomic accounting correctness.
