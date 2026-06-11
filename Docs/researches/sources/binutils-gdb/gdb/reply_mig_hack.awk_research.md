# Research: sources/binutils-gdb/gdb/reply_mig_hack.awk

Source group: `group-000348-6c35ba7bdb22`
Grouped report: `Docs/researches/groups/group-000348-6c35ba7bdb22_research.md`

## `sources/binutils-gdb/gdb/reply_mig_hack.awk`
- Purpose: post-processes Mach Interface Generator reply-server output so reply handlers can accept “error-only” replies, matching MIG’s error-return behavior.
- Important symbols/flow: `parse_phase` drives a strict state machine over generated C; it records the first argument type/name (`arg_type_code_name[0]`, `arg_name[0]`), collects type-check structure names (`arg_check_name[]`), captures the user handler symbol (`user_function_name`), then injects an early-return block before MIG type-check code.
- Dependencies/configuration: depends entirely on exact textual patterns in MIG output such as `mig_internal void _X..._reply`, `typedef struct`, `} Request`, `mig_external kern_return_t`, and `#if TypeCheck`. It prints transformed C source directly.
- Integration role: build-time source-massaging step for generated reply server code; it is not general-purpose AWK, but a narrowly targeted compatibility shim for Mach/GDB reply handling.
- Risks/study notes: comments already flag extreme fragility. The script assumes struct layout, naming conventions, and that coercing `user_function_name` to a two-argument function pointer is acceptable. Any MIG output format change, union-heavy request structs, or different handler signatures can silently break the transform.
