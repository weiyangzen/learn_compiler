## `sources/llvm-project/llvm/lib/Support/regcomp.c`
- Purpose: implements `llvm_regcomp`, parsing POSIX BRE/ERE/pure-string regex syntax into the internal strip program (`sop[]`) stored in `re_guts`.
- Important symbols/config: `struct parse` carries parser state; `NPAREN` is hard-limited to 21 slots for remembered captures/backrefs; parser macros (`PEEK`, `EMIT`, `INSERT`, `AHEAD`, etc.) build strip opcodes from `regex2.h`; `DUPMAX`/`REGINFINITY` bound `{m,n}` repetition counts.
- Dependencies/integration: depends on `regex_impl.h` public types/flags, `regex2.h` opcode and `re_guts` layout, and `regutils.h` utilities/assertions; output is consumed by `regexec.c`/`regengine.inc`, while failures unwind through `llvm_regfree`.
- Risks/study notes: byte-oriented ASCII/POSIX tables only; collating/equivalence/multichar support is explicitly incomplete (`mcinvert`, `mccase`, `p_b_eclass`); backrefs above 20 are rejected even if more groups exist; counted repetition expands recursively and can grow strip size/match cost significantly; `findmust` and `categorize` are important optimization passes after parse.

## `sources/llvm-project/llvm/lib/Support/regengine.inc`
- Purpose: shared regex execution engine template, included twice by `regexec.c` to instantiate small-bitset and large-array state machines.
- Important symbols/config: `struct match` holds runtime state; `matcher` drives matching; `fast` finds a candidate end quickly, `slow` refines exact endpoints, `dissect` reconstructs submatches for non-backref regexes, `backref` handles recursive backreference matching, and `step` advances NFA states through strip opcodes.
- Dependencies/integration: relies on macro-supplied state representation (`STATESETUP`, `FWD`, `BACK`, `ISSET`, etc.) and on `re_guts->strip`, character sets, anchors, and `must` prefilter produced by compilation.
- Risks/study notes: backreference handling is recursive and potentially expensive; `MAX_RECURSION` only guards zero-length backref recursion, not general pathological backtracking; `step_back` is a heuristic optimizer that assumes leading fixed `OCHAR` patterns when possible; anchors/word-boundaries are simulated with synthetic non-character codes (`BOL`, `EOL`, `BOW`, `EOW`).

## `sources/llvm-project/llvm/lib/Support/regerror.c`
- Purpose: implements `llvm_regerror`, translating regex error codes to human-readable messages or symbolic names.
- Important symbols/config: `rerrs[]` is the authoritative table for code/name/message mapping; supports `REG_ITOA` and `REG_ATOI` conversion modes; `regatoi` uses `preg->re_endp` as an input string when converting names back to numbers.
- Dependencies/integration: uses `regex_impl.h` flags and `llvm_regex_t`, plus `llvm_strlcpy` from `regstrlcpy.c` for bounded copies.
- Risks/study notes: this code assumes the caller provides a valid `preg`/`re_endp` for `REG_ATOI`; unknown codes fall back to `"*** unknown regexp error code ***"` or a generated `"REG_0x..."` name.

## `sources/llvm-project/llvm/lib/Support/regex2.h`
- Purpose: defines the internal regex VM format: strip opcodes, character-set representation, and `struct re_guts`.
- Important symbols/config: `sop`/`sopno` encode operators with `OPRMASK`, `OPDMASK`, `OPSHIFT`; opcodes like `OCHAR`, `OPLUS_`, `O_PLUS`, `OCH_`, `OOR1`, `OOR2` define the compiled NFA-like program; `cset` stores bracket classes as columnar bitsets plus optional multichar strings.
- Dependencies/integration: included by compiler/executor/free paths; `re_guts` fields such as `strip`, `sets`, `categories`, `must`, `backrefs`, and `nplus` are filled by `regcomp.c` and consumed by `regexec.c`.
- Risks/study notes: operand space is capped by the 27-bit `OPND` field; representation is single-byte/`char` oriented (`OUT`, `ISWORD`, `catspace[NC]`), so this engine is not Unicode-aware; comments around branching/loop opcodes are essential for understanding `step()` and `dissect()` behavior.

## `sources/llvm-project/llvm/lib/Support/regex_impl.h`
- Purpose: internal/public-facing API header for LLVM’s bundled regex implementation.
- Important symbols/config: defines `llvm_regoff_t`, `llvm_regmatch_t`, `llvm_regex_t`, compile flags (`REG_EXTENDED`, `REG_ICASE`, `REG_NEWLINE`, `REG_PEND`, etc.), exec flags (`REG_STARTEND`, `REG_BACKR`, `REG_LARGE`), and error codes.
- Dependencies/integration: `llvm_regex_t.re_g` points at `struct re_guts` from `regex2.h`; all core entry points (`llvm_regcomp`, `llvm_regexec`, `llvm_regfree`, `llvm_regerror`, `llvm_strlcpy`) are declared here with `extern "C"` guards.
- Risks/study notes: `re_magic`/`re_g->magic` are ABI-level validity sentinels; `REG_PEND` relies on caller-populated `re_endp`; `REG_BACKR` and `REG_LARGE` expose engine-selection behavior to callers.

## `sources/llvm-project/llvm/lib/Support/regexec.c`
- Purpose: wraps execution entrypoint `llvm_regexec` and instantiates two engine variants from `regengine.inc`.
- Important symbols/config: first inclusion builds the “small” engine using a `long` bitset (`states1`); second inclusion builds the “large” engine using heap-backed byte arrays; `llvm_regexec` chooses between `smatcher` and `lmatcher` based on `g->nstates` and `REG_LARGE`.
- Dependencies/integration: consumes compiled `re_guts` from `llvm_regcomp`; relies on `regex2.h` magic values and on macro-specialized versions of all engine functions from `regengine.inc`.
- Risks/study notes: there is an explicit `FIXME` that the small engine assumes `states` is `long`; correctness depends on `g->nstates <= CHAR_BIT*sizeof(long)` for that path; non-debug builds mask `eflags` down to a small supported subset before execution.

## `sources/llvm-project/llvm/lib/Support/regfree.c`
- Purpose: implements `llvm_regfree`, releasing all heap-owned pieces of a compiled regex.
- Important symbols/config: validates `preg->re_magic == MAGIC1` and `g->magic == MAGIC2`, then frees `strip`, `sets`, `setbits`, `must`, and finally `re_guts`.
- Dependencies/integration: paired cleanup path for `llvm_regcomp`, including error cleanup when compilation partially succeeds before failure.
- Risks/study notes: invalid/mismatched magic causes silent return rather than diagnostics; it invalidates the object by zeroing magic fields but does not null all pointers afterward.

## `sources/llvm-project/llvm/lib/Support/regstrlcpy.c`
- Purpose: provides `llvm_strlcpy`, an OpenBSD-derived bounded string copy helper used by the regex subsystem.
- Important symbols/config: always NUL-terminates if `siz != 0`, returns full source length, and therefore lets callers detect truncation via `retval >= siz`.
- Dependencies/integration: used by `regerror.c` and `regcomp.c` multichar-set handling (`mcadd`) for safer copying.
- Risks/study notes: behavior matches standard `strlcpy` expectations; this is portability scaffolding, not regex-specific logic.

## `sources/llvm-project/llvm/lib/Support/regutils.h`
- Purpose: small shared utility header for the regex implementation.
- Important symbols/config: defines `NC` as the full signed-char domain width, `uch` as `unsigned char`, and optionally remaps `memmove` to `bcopy` under `USEBCOPY`.
- Dependencies/integration: included by nearly every regex source file; assertions are centrally controlled here.
- Risks/study notes: if `REDEBUG` is not set, this header defines `NDEBUG` before including `<assert.h>`, disabling assertions in including translation units; `NC` and related logic reinforce that the engine categorizes bytes, not multibyte characters.

## `sources/llvm-project/llvm/lib/Support/rpmalloc/malloc.c`
- Purpose: override layer for `rpmalloc`, exposing libc allocation APIs and C++ `new`/`delete` ABI symbols, plus preload-style process/thread initialization hooks.
- Important symbols/config: platform-selection macros (`ARCH_64BIT`, `USE_IMPLEMENT`, `USE_INTERPOSE`, `USE_ALIAS`, `ENABLE_OVERRIDE`, `ENABLE_PRELOAD`) control whether functions are emitted directly, interposed on Apple, or aliased on ELF-like systems; many Itanium ABI mangled symbols (`_Znwm`, `_ZdlPv`, etc.) are exported explicitly.
- Dependencies/integration: forwards to allocator primitives such as `rpmalloc`, `rpcalloc`, `rprealloc`, `rpfree`, `rpaligned_alloc`, and thread lifecycle helpers; integrates with `pthread_create`, constructors/destructors, and glibc `__libc_*` entrypoints when enabled.
- Risks/study notes: this file is highly ABI- and platform-sensitive; visible code shows suspicious signature/identifier issues in the 32-bit C++ delete branch (`align`/`a` mismatches) and a likely bad interpose pair mapping `calloc` to `rpmalloc` rather than `rpcalloc`; preload/thread interception paths depend on dynamic linker behavior (`dlsym`, `RTLD_NEXT`, Mach interpose sections), so this file is the highest binary-tooling risk in the manifest.
