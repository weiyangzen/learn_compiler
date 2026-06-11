## `sources/libbpf/src/bpf_helper_defs.h`
Purpose: auto-generated ABI header that exposes kernel BPF helper functions to BPF C programs as `static ... (* const helper)(...) = (void *)ID;`. It is the low-level contract layer beneath higher-level convenience headers.

Important symbols/configuration:
- Forward declarations for all helper-related kernel/BPF structs (`__sk_buff`, `xdp_md`, `bpf_sock`, `bpf_dynptr`, `bpf_timer`, etc.) keep the header self-contained without full type definitions.
- `__bpf_fastcall` conditionally maps to `__attribute__((bpf_fastcall))` when supported; visible on some helpers such as `bpf_get_smp_processor_id`.
- Helpers are bound to fixed numeric IDs (`bpf_map_lookup_elem = (void *)1` through `bpf_cgrp_storage_delete = (void *)211` in this excerpt). That numbering is the ABI-sensitive part.
- The comments are effectively embedded reference docs: supported flags, expected context types, return conventions, and helper-specific verifier rules.

Dependencies:
- Requires prior inclusion of type definitions such as `__u32`, `__u64`, `__s64`, `__be16`; `bpf_helpers.h` explicitly warns that users must include `vmlinux.h` or `linux/types.h` first.
- Depends on kernel helper ID stability and on program-type-specific context structs declared elsewhere.

Integration role:
- This is the foundational helper surface consumed by `bpf_helpers.h` and by user BPF programs compiled against libbpf conventions.
- It bridges C source to kernel helper-call instructions without needing libc or ordinary function linking.
- The file spans most major helper families visible here: map operations, packet mutation, checksuming, socket lookup/redirection, tracing/perf output, ring buffer, dynptr, timers, task/cgroup/inode/socket local storage, sysctl, BTF formatting, syncookie, and syscall wrappers.

Risks:
- ABI drift is the central risk: wrong helper ID, wrong signature, or stale generated content would silently miscompile BPF programs.
- Many helpers are context-restricted; comments show that availability depends on program type, kernel config, or runtime object kind. Using the right prototype does not guarantee verifier acceptance.
- Many packet-mutating helpers explicitly invalidate earlier direct-packet-access pointer proofs; callers must revalidate bounds after calls.
- Some helpers return borrowed or referenced kernel objects (`bpf_sk_lookup_*`, `bpf_kptr_xchg`) that must be released or transferred correctly.
- The header is large and mostly declarative, so mistakes often come from misuse rather than implementation bugs in this file itself.

Study notes:
- Read it as an ABI catalogue, not hand-written logic.
- Group helpers mentally by subsystem instead of memorizing the full list.
- The comments often encode verifier requirements and lifecycle rules more usefully than the prototypes alone.

## `sources/libbpf/src/bpf_helpers.h`
Purpose: high-level authoring header for libbpf-style BPF programs. It layers C macros, attributes, and small inline utilities on top of `bpf_helper_defs.h` to make maps, programs, sections, logging, and iterators ergonomic and verifier-friendly.

Important symbols/configuration:
- Map/BTF declaration DSL:
  - `__uint`, `__type`, `__array`, `__ulong` are the standard libbpf map-definition field macros.
- ELF placement:
  - `SEC(name)` places programs/maps/licenses/externs into libbpf-interpreted ELF sections, with GCC-vs-Clang handling to suppress ignored-attribute noise.
- Inlining/visibility:
  - `__always_inline`, `__noinline`, `__weak`, `__hidden`.
  - `__hidden` is specifically documented as improving verifier treatment of non-static subprograms.
- CO-RE-safe utilities:
  - custom `offsetof` and `container_of` avoid patterns that can break field-offset relocation.
- Optimization control:
  - `barrier()` and `barrier_var()` prevent compiler transformations that can confuse the verifier.
  - `__bpf_unreachable()` intentionally traps if a supposedly-dead path survives compilation.
- Tail-call helper:
  - `bpf_tail_call_static()` uses inline BPF asm to force constant slot usage and preserve verifier/JIT assumptions for prog-array patching.
- Metadata/BTF annotations:
  - `__kconfig`, `__ksym`, `__kptr`, `__percpu_kptr`, `__uptr`, plus argument tags like `__arg_ctx`, `__arg_nonnull`, `__arg_trusted`.
- Variadic formatting helpers:
  - `BPF_SEQ_PRINTF`, `BPF_SNPRINTF`, `bpf_printk`, `bpf_stream_printk`, backed by the `___bpf_fill*` argument-packing macros.
- Iterator helpers:
  - weak `__ksym` declarations for `bpf_iter_num_*`.
  - `bpf_for_each`, `bpf_for`, and `bpf_repeat` wrap open-coded iterators into C `for` loops using cleanup attributes.

Dependencies:
- Directly includes `bpf_helper_defs.h`.
- Relies heavily on Clang/GCC builtins, statement expressions, cleanup attributes, `_Pragma`, `typeof`, and BPF backend behavior.
- Some pieces are conditional on compiler and target:
  - `bpf_tail_call_static()` is only emitted for supported compiler versions and `__bpf__`.
  - `bpf_ksym_exists()` differs for Clang vs GCC.

Integration role:
- This is the normal include users reach for when writing libbpf-based BPF code.
- It standardizes how BPF objects are declared in ELF/BTF so libbpf can discover maps, programs, externs, pinned objects, and kconfig/ksym references.
- It also encodes common verifier workarounds and compiler-shaping tricks in one place, reducing per-program boilerplate.

Risks:
- Macro-heavy API means error messages can be opaque, especially around variadic wrappers and iterator expansions.
- `SEC()` behavior intentionally differs between GCC and Clang because of compiler bugs/warnings; portability depends on those conditionals staying correct.
- `bpf_tail_call_static()` relies on exact inline-asm register setup and clobbers; changes here are JIT/verifier sensitive.
- `BPF_NO_GLOBAL_DATA` changes printk format storage semantics, which affects compatibility with environments that disallow global data sections.
- Iterator helpers depend on weak ksym support and cleanup-attribute codegen; toolchain regressions can break them.

Study notes:
- This file is best understood as three layers: declaration macros, compiler/verifier control macros, and convenience wrappers for logging/iteration.
- The `___bpf_fill*` and `___bpf_narg` machinery is reused across multiple formatting helpers; once understood, the rest of the macro stack is easier to read.
- `__hidden`, custom `offsetof`, and `barrier_var()` are small but important verifier-oriented details.

## `sources/libbpf/src/bpf_prog_linfo.c`
Purpose: small libbpf runtime utility for owning, validating, and searching BPF program line-info (`struct bpf_line_info`) and JITed-address-to-line mappings from `struct bpf_prog_info`.

Important symbols/configuration:
- `struct bpf_prog_linfo` stores copied snapshots of:
  - raw translated line info (`raw_linfo`)
  - raw JITed line info (`raw_jited_linfo`)
  - per-JIT-function line-info counts (`nr_jited_linfo_per_func`)
  - starting indices of each JITed function inside the line-info arrays (`jited_linfo_func_idx`)
  - record sizes and counts
- `dissect_jited_func()` is the core validator/index builder.
  - Assumes first JITed line-info address matches `ksym_func[0]`.
  - Walks the JITed line-info stream, splits it by function start address, verifies addresses strictly increase within a function, and sanity-checks prior function length against `ksym_len`.
- `bpf_prog_linfo__new()` copies info out of `bpf_prog_info`, validates minimal record sizes, and optionally builds JITed-function indexing if enough JIT metadata is present.
- `bpf_prog_linfo__lfind()` performs linear search by translated instruction offset.
- `bpf_prog_linfo__lfind_addr_func()` performs linear search by JITed address within a selected JITed function.

Dependencies:
- Uses kernel UAPI types from `<linux/bpf.h>` and libbpf public/internal headers.
- Depends on `struct bpf_prog_info` fields being populated consistently by the kernel.
- Uses `offsetof(struct bpf_line_info, file_name_off)` as the minimum safe readable prefix.

Integration role:
- This file gives libbpf a stable owned copy of kernel-provided line metadata and lookup helpers for symbolization/introspection features.
- It sits between raw `bpf_prog_info` retrieval and higher-level consumers that want source-line mapping for translated or JITed instructions.

Risks:
- Search is linear in line-info count; fine for occasional lookups, but not optimized for repeated large-scale queries.
- `bpf_prog_linfo__new()` returns a partially populated object when JIT metadata is missing or incomplete; callers must not assume JIT lookup support just because construction succeeded.
- Error reporting is coarse: the constructor collapses many failures to `EINVAL`, which simplifies API behavior but hides exact causes.
- Pointer arithmetic is done on `void *`, relying on compiler extensions accepted in libbpf’s build environment.
- Correctness depends on kernel ordering guarantees: JITed line-info addresses must start at function entry and increase monotonically within a function.

Study notes:
- The most important invariant is that translated line-info count and JITed line-info count match when JIT support is used.
- `jited_linfo_func_idx` plus `nr_jited_linfo_per_func` effectively creates a per-function slice view over flat arrays.
- Both find helpers return the last line-info record whose offset/address does not exceed the queried point.

## `sources/libbpf/src/bpf_tracing.h`
Purpose: tracing-oriented convenience header that abstracts architecture-specific `pt_regs` layouts and provides typed wrapper macros for fentry/tp_btf, kprobe/kretprobe, uprobe, and syscall probes.

Important symbols/configuration:
- Target-arch detection:
  - Prefers explicit `__TARGET_ARCH_xxx` defines, otherwise falls back to compiler architecture macros.
  - Sets `bpf_target_*` and `bpf_target_defined`.
- Per-architecture register mapping:
  - Defines `__PT_PARMn_REG`, `__PT_PARMn_SYSCALL_REG`, `__PT_RET_REG`, `__PT_FP_REG`, `__PT_RC_REG`, `__PT_SP_REG`, `__PT_IP_REG`.
  - Handles special user-space-visible register structs on some arches via `__PT_REGS_CAST`.
  - Extra helper structs like `pt_regs___arm64`, `pt_regs___riscv`, `pt_regs___s390` expose syscall-original registers for CO-RE reads.
- Generic access macros:
  - `PT_REGS_PARMn`, `PT_REGS_*_CORE`, `PT_REGS_PARMn_SYSCALL`, `PT_REGS_SYSCALL_REGS`, `BPF_KPROBE_READ_RET_IP`, `BPF_KRETPROBE_READ_RET_IP`.
- Program-definition wrappers:
  - `BPF_PROG` for generic typed `u64[]` trampoline contexts.
  - `BPF_PROG2` extends this to struct/union args that may consume two `u64` slots.
  - `BPF_KPROBE`, `BPF_KRETPROBE`, `BPF_UPROBE`, `BPF_URETPROBE`.
  - `BPF_KSYSCALL`/`BPF_KPROBE_SYSCALL` hide syscall-wrapper vs non-wrapper calling convention differences using `extern _Bool LINUX_HAS_SYSCALL_WRAPPER __kconfig`.

Dependencies:
- Includes `bpf_helpers.h`, so it depends on the helper ABI layer and CO-RE support macros such as `BPF_CORE_READ`.
- Requires architecture-specific kernel/user register structure layouts to match the selected target.
- Uses compiler extensions heavily: statement expressions, variadic macro dispatch, `typeof`, `__builtin_choose_expr`.

Integration role:
- This is the author-facing tracing abstraction in libbpf. It lets one write portable-ish tracing BPF code using named typed arguments instead of raw register extraction.
- It centralizes architecture quirks so user probe code can stay largely architecture-agnostic.
- `BPF_KSYSCALL` is especially important for syscall probes because it hides `CONFIG_ARCH_HAS_SYSCALL_WRAPPER` differences.

Risks:
- Wrong or missing target-arch selection breaks argument decoding completely; the fallback macros intentionally emit compile-time errors through `__BPF_TARGET_MISSING`.
- `BPF_PROG2` exists because struct arguments can span two `u64` slots; using `BPF_PROG` in those cases would misdecode the trampoline context.
- Syscall handling is explicitly incomplete for some historical arch-specific quirks (`mmap`, `clone`, socketcall, compat syscalls).
- The header mixes direct register access and CO-RE reads depending on architecture and wrapper mode; portability depends on matching the real kernel/userspace-exposed register type.
- Many macros suppress `-Wint-conversion`, so type mismatches may compile more easily than they should.

Study notes:
- Read the file in layers: target detection, arch register maps, generic `PT_REGS_*` API, then probe-definition macros.
- `BPF_KPROBE` and `BPF_KSYSCALL` are thin adapters over the same idea: decode raw context into a typed inline helper call.
- `BPF_PROG2` is the key advanced macro; its register-counting and union-casting machinery is what makes typed struct arguments work for trampoline-based tracing.
