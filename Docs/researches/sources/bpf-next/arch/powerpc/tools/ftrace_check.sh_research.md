# Research: sources/bpf-next/arch/powerpc/tools/ftrace_check.sh

Source group: `group-000854-95799ba161a3`
Grouped report: `Docs/researches/groups/group-000854-95799ba161a3_research.md`

## `sources/bpf-next/arch/powerpc/tools/ftrace_check.sh`
- Purpose: post-link sanity check that `ftrace_caller` and `ftrace_tramp_text` stay within PowerPC branch reach limits.
- Important symbols/config: extracts `_stext`, `ftrace_caller`, and `ftrace_tramp_text` via `nm`, computes offsets with `bc`, then enforces `< 32MiB` and `< 64MiB` constraints.
- Dependencies: supplied `nm`, target `vmlinux`, `grep`, `cut`, `tr`, `bc`.
- Integration role: build-time guard against kernel text layout breaking direct or trampoline-assisted ftrace calls.
- Risks: assumes symbol names and section placement are stable. Failing the check pushes users toward disabling tracing or shrinking text, but does not auto-remediate.
- Study notes: useful when studying PowerPC branch-distance constraints for tracing codegen.
