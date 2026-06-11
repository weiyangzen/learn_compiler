# Research: sources/bpf-next/arch/s390/kernel/reipl.S

Source group: `group-000869-2e0364a52806`
Grouped report: `Docs/researches/groups/group-000869-2e0364a52806_research.md`

## `sources/bpf-next/arch/s390/kernel/reipl.S`
Purpose: assembly helper that stores the current CPU’s architectural status into lowcore save areas, then tail-calls a supplied function.

- `store_status` saves GPRs, control registers, access registers, FP registers, FPC, CPU timer, prefix register, clock comparator, and current PSW into lowcore fields such as `__LC_GPREGS_SAVE_AREA`, `__LC_CREGS_SAVE_AREA`, and `__LC_PSW_SAVE_AREA`.
- Calling convention is explicit in comments: `%r2` is the callback function pointer, `%r3` its argument. The code preserves the callback in `%r9`, moves `%r3` into `%r2`, then branches via `BR_EX`.
- Uses lowcore access helpers/macros (`STMG_LC`, `GET_LC`) and a local `.bss` scratch symbol `clkcmp` to capture the clock comparator for copying.
- Integration role: this is restart/re-IPL support infrastructure where a full machine snapshot must be preserved before invoking follow-up logic.
- Risks: low-level save format is ABI-like and tied to lowcore offsets; any offset mismatch would corrupt restart state.
