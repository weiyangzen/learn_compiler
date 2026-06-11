# Research: sources/bpf-next/kernel/bpf/check_btf.c

Source group: `group-003901-5f14c9575b43`
Grouped report: `Docs/researches/groups/group-003901-5f14c9575b43_research.md`

## `sources/bpf-next/kernel/bpf/check_btf.c`
- Purpose: verifier-side validation of program BTF metadata: function info, line info, and CO-RE relocation records, plus policy checks for abnormal-return instructions in subprograms.
- Important symbols: `check_abnormal_return()` rejects `LD_ABS` and `tail_call` in non-entry subprograms without acceptable BTF; `check_btf_func_early()` validates record sizing/order/type IDs before full verifier work; `check_btf_func()` matches BTF functions to discovered subprog layout and annotates subprog names/linkage.
- Line/relocation handling: `check_btf_line()` enforces monotonically increasing `insn_off`, valid source/file string offsets, and presence of at least one line record per subprog start; `check_core_relo()` validates record sizing and insn alignment (`insn_off % 8 == 0`) before calling `bpf_core_apply()`.
- Integration role: `bpf_check_btf_info_early()` acquires the program BTF from `prog_btf_fd` and stores it in `prog->aux->btf`; `bpf_check_btf_info()` completes full validation and populates `prog->aux->{func_info,func_info_aux,linfo,nr_linfo}`.
- Risks/study notes: user/kernel ABI is versioned by record sizes, so tail-zero checks and writeback of expected sizes are important compatibility behavior; `func_info_cnt` must match `env->subprog_cnt`; non-scalar BTF return types block `LD_ABS`/`tail_call` in subprogs.
