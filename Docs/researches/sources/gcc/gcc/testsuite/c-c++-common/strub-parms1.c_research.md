# Research: sources/gcc/gcc/testsuite/c-c++-common/strub-parms1.c

## Purpose
- Exercises compile-time behavior and expected optimizer or diagnostic results.
- The file targets stack scrubbing (`strub`) semantics, usually by checking expansion, call shape, attribute propagation, or unsupported cases.

## Important APIs/Data Structures
- Locally defined functions: `__attribute__`.
- Named data structures in local text: structs `large_arg`.
- Compiler builtins exercised directly: `__builtin_apply_args`.
- Attributes appear in the source, including `__strub__ ("internal"`.

## Control Flow
- Local function flow summary: `__attribute__`: calls `__strub__`, `small_args`. `__attribute__`: calls `__strub__`, `large_byref_arg`. `__attribute__`: calls `__strub__`, `std_arg`, `va_start`. `__attribute__`: calls `__strub__`, `apply_args`, `__builtin_apply_args`.

## Dependencies
- System headers referenced: `<stdarg.h>`.
- Target/harness gating appears via directives such as `dg-require-effective-target strub`.

## Integration Points
- The file integrates with DejaGnu through directives including `dg-do compile`; `dg-options "-fstrub=strict -fdump-ipa-strub"`; `dg-require-effective-target strub`; `dg-final { scan-ipa-dump "\n(void )?\[^ \]*small_args\[^ \]*.strub.\[0-9\]* \[(\]int i, long long int l, void \\* p, void \\* \\* q, double d, char c, void \\* &\[^&,\]*.strub.watermark_ptr\[)\]" "strub"`; `dg-final { scan-ipa-dump " \[^ \]*small_args\[^ \]*.strub.\[0-9\]* \[(\]\[^&\]*&.strub.watermark.\[0-9\]*\[)\]" "strub"`; `dg-final { scan-ipa-dump "\n(void )?\[^ \]*large_byref_arg\[^ \]*.strub.\[0-9\]* \[(\]struct large_arg & la, void \\* &\[^&,\]*.strub.watermark_ptr\[)\]" "strub"`; `dg-final { scan-ipa-dump " \[^ \]*large_byref_arg\[^ \]*.strub.\[0-9\]* \[(\]&\[^&\]*&.strub.watermark.\[0-9\]*\[)\]" "strub"`; `dg-final { scan-ipa-dump "\n(void )?\[^ \]*std_arg\[^ \]*.strub.\[0-9\]* \[(\]int i, \[^&,\]* &\[^&,\]*.strub.va_list_ptr, void \\* &\[^&,\]*.strub.watermark_ptr\[)\]" "strub"`; ....
- Success is tied to textual scans of dumps/assembly/RTL rather than only compilation success: `dg-final { scan-ipa-dump "\n(void )?\[^ \]*small_args\[^ \]*.strub.\[0-9\]* \[(\]int i, long long int l, void \\* p, void \\* \\* q, double d, char c, void \\* &\[^&,\]*.strub.watermark_ptr\[)\]" "strub"`; `dg-final { scan-ipa-dump " \[^ \]*small_args\[^ \]*.strub.\[0-9\]* \[(\]\[^&\]*&.strub.watermark.\[0-9\]*\[)\]" "strub"`; `dg-final { scan-ipa-dump "\n(void )?\[^ \]*large_byref_arg\[^ \]*.strub.\[0-9\]* \[(\]struct large_arg & la, void \\* &\[^&,\]*.strub.watermark_ptr\[)\]" "strub"`; `dg-final { scan-ipa-dump " \[^ \]*large_byref_arg\[^ \]*.strub.\[0-9\]* \[(\]&\[^&\]*&.strub.watermark.\[0-9\]*\[)\]" "strub"`; `dg-final { scan-ipa-dump "\n(void )?\[^ \]*std_arg\[^ \]*.strub.\[0-9\]* \[(\]int i, \[^&,\]* &\[^&,\]*.strub.va_list_ptr, void \\* &\[^&,\]*.strub.watermark_ptr\[)\]" "strub"`; `dg-final { scan-ipa-dump " \[^ \]*std_arg\[^ \]*.strub.\[0-9\]* \[(\]\[^&\]*&.strub.va_list.\[0-9\]*, &.strub.watermark.\[0-9\]*\[)\]" "strub"`.

## Risks
- Dump/assembly scan expectations are brittle against optimizer reshaping, pass renaming, or target-specific formatting changes.
- The file is target- or mode-sensitive; behavior can differ with ABI, PIE/PIC mode, available runtime support, or effective-target predicates.

## Test/Build Signals
- Declared test action: `compile`.
- Option signals: `dg-options "-fstrub=strict -fdump-ipa-strub"`.
- Post-build checks: `dg-final { scan-ipa-dump "\n(void )?\[^ \]*small_args\[^ \]*.strub.\[0-9\]* \[(\]int i, long long int l, void \\* p, void \\* \\* q, double d, char c, void \\* &\[^&,\]*.strub.watermark_ptr\[)\]" "strub"`; `dg-final { scan-ipa-dump " \[^ \]*small_args\[^ \]*.strub.\[0-9\]* \[(\]\[^&\]*&.strub.watermark.\[0-9\]*\[)\]" "strub"`; `dg-final { scan-ipa-dump "\n(void )?\[^ \]*large_byref_arg\[^ \]*.strub.\[0-9\]* \[(\]struct large_arg & la, void \\* &\[^&,\]*.strub.watermark_ptr\[)\]" "strub"`; `dg-final { scan-ipa-dump " \[^ \]*large_byref_arg\[^ \]*.strub.\[0-9\]* \[(\]&\[^&\]*&.strub.watermark.\[0-9\]*\[)\]" "strub"`; `dg-final { scan-ipa-dump "\n(void )?\[^ \]*std_arg\[^ \]*.strub.\[0-9\]* \[(\]int i, \[^&,\]* &\[^&,\]*.strub.va_list_ptr, void \\* &\[^&,\]*.strub.watermark_ptr\[)\]" "strub"`; `dg-final { scan-ipa-dump " \[^ \]*std_arg\[^ \]*.strub.\[0-9\]* \[(\]\[^&\]*&.strub.va_list.\[0-9\]*, &.strub.watermark.\[0-9\]*\[)\]" "strub"`; `dg-final { scan-ipa-dump-times "va_start \\(" 1 "strub"`; `dg-final { scan-ipa-dump-times "va_copy \\(" 1 "strub"`; ....
- Environment gating: `dg-require-effective-target strub`.
