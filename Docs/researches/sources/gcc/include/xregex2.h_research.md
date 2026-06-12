# Research: sources/gcc/include/xregex2.h

## Purpose
This header is the substantive regex interface: a renamed copy of GNU regex declarations supporting both GNU and POSIX regex APIs, syntax selection, compiled-pattern management, matching, searching, and error reporting.

## Important APIs/Data Structures
Key configuration types are `reg_syntax_t`, `reg_errcode_t`, `regex_t`/`struct re_pattern_buffer`, `struct re_registers`, and `regmatch_t`. Important syntax flags include `RE_CHAR_CLASSES`, `RE_INTERVALS`, `RE_NO_BK_PARENS`, `RE_NO_BK_VBAR`, `RE_CONTEXT_INDEP_OPS`, and composed presets like `RE_SYNTAX_GREP`, `RE_SYNTAX_EGREP`, `RE_SYNTAX_POSIX_BASIC`, and `RE_SYNTAX_POSIX_EXTENDED`.

`struct re_pattern_buffer` stores the compiled bytecode buffer, allocation state, syntax, fastmap, translation table, subexpression count, and bitfields controlling register allocation and anchor behavior. Primary APIs are `re_set_syntax`, `re_compile_pattern`, `re_compile_fastmap`, `re_search`, `re_search_2`, `re_match`, `re_match_2`, `re_set_registers`, and the POSIX layer `regcomp`, `regexec`, `regerror`, `regfree`.

## Control Flow
The normal lifecycle is set syntax, compile a pattern into `re_pattern_buffer`, optionally build a fastmap, then search or match against one or two string segments. Capture-group storage is either internally allocated or caller-provided via `re_set_registers`. The POSIX wrappers provide the same general flow through the `regex_t` alias and `regmatch_t` arrays. Error paths are represented by `reg_errcode_t` values and string-returning compile interfaces.

## Dependencies
The header is largely self-contained but depends on compiler feature detection for `restrict` handling and C/C++ linkage. It assumes an implementation that understands the documented syntax flags and pattern-buffer internals.

## Integration Points
This interface is suitable for tools that need GNU regex semantics, POSIX compatibility, or both. It integrates with callers that want fine-grained syntax control or optimized repeated searches through fastmaps and reusable compiled buffers.

## Risks
The API exposes internal compiled-buffer fields directly, so callers can misconfigure storage or flags before and after compilation. Syntax behavior is highly configurable and easy to misuse if the wrong preset is selected. Some return channels use `const char *` error strings while others use numeric error codes, so mixed-style error handling is required.

## Test/Build Signals
The dense set of syntax flags and predefined syntax profiles provides a clear matrix for tests. Fastmap generation, two-segment search (`re_search_2`/`re_match_2`), register-allocation modes, and POSIX/GNU API parity are all explicit verification targets.
