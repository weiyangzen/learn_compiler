# Research: sources/gcc/gcc/cp/cfns.gperf

## Purpose

`cfns.gperf` is the hand-maintained source list for GCC C++ front-end logic that needs to recognize standard C library functions as non-throwing library calls. The file explicitly says the generated result is used by `nothrow_libfn_p`, and it encodes which function names are accepted together with the C standard version that introduced them ([sources/gcc/gcc/cp/cfns.gperf](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/cp/cfns.gperf:25), [sources/gcc/gcc/cp/cfns.gperf](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/cp/cfns.gperf:26)).

## Important APIs/Data Structures

- `struct libc_name_struct { const char *name; int c_ver; };` defines the record shape consumed by gperf and later emitted into the generated header. `name` is the function spelling and `c_ver` is the C standard version tag, with examples `89`, `99`, and `11` present in the table ([sources/gcc/gcc/cp/cfns.gperf](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/cp/cfns.gperf:23)).
- Gperf directives establish the output contract:
  - `%language=C++`
  - `%define class-name libc_name`
  - `%struct-type`
  These directives mean the generated artifact will be a C++ class named `libc_name` that returns pointers to `libc_name_struct` entries ([sources/gcc/gcc/cp/cfns.gperf](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/cp/cfns.gperf:1), [sources/gcc/gcc/cp/cfns.gperf](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/cp/cfns.gperf:2), [sources/gcc/gcc/cp/cfns.gperf](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/cp/cfns.gperf:3)).
- The keyword table is organized as newline-separated `name, version` records. The live entries span C89 functions such as `abs`, `memcpy`, and `strftime`; C99 additions such as `cacos`, `snprintf`, and `vsscanf`; and C11 additions such as `aligned_alloc`, `timespec_get`, `mbrtoc16`, and `c32rtomb` ([sources/gcc/gcc/cp/cfns.gperf](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/cp/cfns.gperf:36), [sources/gcc/gcc/cp/cfns.gperf](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/cp/cfns.gperf:137), [sources/gcc/gcc/cp/cfns.gperf](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/cp/cfns.gperf:477), [sources/gcc/gcc/cp/cfns.gperf](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/cp/cfns.gperf:504), [sources/gcc/gcc/cp/cfns.gperf](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/cp/cfns.gperf:532), [sources/gcc/gcc/cp/cfns.gperf](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/cp/cfns.gperf:536)).

## Control Flow

- The file has no executable control flow itself; its role is declarative input to `gperf`.
- The logical flow is:
  1. Define the output schema and generator settings.
  2. Enumerate functions that should be recognized as safe non-throwing libc entry points.
  3. Comment out functions that are intentionally excluded because they can invoke user code, act as POSIX cancellation points, are delivered via signal handlers, or are usually macros rather than ordinary functions ([sources/gcc/gcc/cp/cfns.gperf](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/cp/cfns.gperf:33), [sources/gcc/gcc/cp/cfns.gperf](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/cp/cfns.gperf:35), [sources/gcc/gcc/cp/cfns.gperf](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/cp/cfns.gperf:46), [sources/gcc/gcc/cp/cfns.gperf](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/cp/cfns.gperf:60), [sources/gcc/gcc/cp/cfns.gperf](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/cp/cfns.gperf:150), [sources/gcc/gcc/cp/cfns.gperf](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/cp/cfns.gperf:498)).
  4. Let `gperf` generate a perfect-hash lookup implementation from this canonical list; the generated command line is preserved in `cfns.h` ([sources/gcc/gcc/cp/cfns.h](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/cp/cfns.h:2)).

## Dependencies

- Build-time dependency on `gperf`; the source is not directly compiled into GCC, but transformed into `cfns.h` by the recorded gperf invocation (`-o -C -E -k '1-6,$' -j1 -D -N libc_name_p -L C++`) ([sources/gcc/gcc/cp/cfns.h](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/cp/cfns.h:2)).
- Semantic dependency on C and C++ standard library exception guarantees, stated in the comment block that motivates which functions are allowed ([sources/gcc/gcc/cp/cfns.gperf](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/cp/cfns.gperf:28)).
- Data dependency with the generated header: the struct declaration and every live keyword line become part of `cfns.h`’s `wordlist[]` with `#line` provenance back to this file ([sources/gcc/gcc/cp/cfns.gperf](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/cp/cfns.gperf:23), [sources/gcc/gcc/cp/cfns.h](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/cp/cfns.h:50), [sources/gcc/gcc/cp/cfns.h](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/cp/cfns.h:132)).

## Integration Points

- Primary integration is indirect: this file feeds the generated `libc_name::libc_name_p` lookup used by C++ front-end nothrow analysis, as documented in the file header ([sources/gcc/gcc/cp/cfns.gperf](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/cp/cfns.gperf:25), [sources/gcc/gcc/cp/cfns.gperf](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/cp/cfns.gperf:26)).
- The `c_ver` field is an integration hook for language-version-aware callers: it gives the consumer enough information to reject names that belong to newer C standards than the current compilation mode.
- Commented-out entries are also an integration contract. They document boundaries where the front end must not assume a library call is exception-free, even if the spelling belongs to the standard library.

## Risks

- Drift risk between `cfns.gperf` and `cfns.h`: changes here require regenerating the header. If regeneration is skipped, the source of truth and compiled lookup diverge.
- Classification risk: a mistaken inclusion can cause the compiler to optimize under a false “nothrow” assumption; a mistaken exclusion can lose optimization opportunities. The comments show the maintainers are already guarding against known edge cases such as cancellation points, user callbacks, and signal delivery ([sources/gcc/gcc/cp/cfns.gperf](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/cp/cfns.gperf:46), [sources/gcc/gcc/cp/cfns.gperf](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/cp/cfns.gperf:60), [sources/gcc/gcc/cp/cfns.gperf](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/cp/cfns.gperf:150)).
- Standards coverage risk: `c_ver` is encoded as raw integers, so callers and maintainers must consistently interpret `89`, `99`, and `11`. The file itself does not validate those tags.
- Macro/function ambiguity risk is called out explicitly for several C11 atomics that are omitted because they are usually macros rather than normal callable functions ([sources/gcc/gcc/cp/cfns.gperf](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/cp/cfns.gperf:498)).

## Test/Build Signals

- The strongest build signal is the generated-header banner in `cfns.h`, which confirms this file was processed by `gperf version 3.1` and records the exact command line used ([sources/gcc/gcc/cp/cfns.h](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/cp/cfns.h:1), [sources/gcc/gcc/cp/cfns.h](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/cp/cfns.h:2)).
- `cfns.h` retains `#line` markers for entries originating from this file, which gives a traceable signal that regeneration preserved source provenance ([sources/gcc/gcc/cp/cfns.h](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/cp/cfns.h:134)).
- No standalone tests or build rules are present in this subset. Within the allowed files, validation evidence is limited to the consistency between this list and the generated lookup header.
