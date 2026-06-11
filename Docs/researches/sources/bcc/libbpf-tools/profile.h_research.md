# Research: sources/bcc/libbpf-tools/profile.h

Source group: `group-000068-854d89c810dd`
Grouped report: `Docs/researches/groups/group-000068-854d89c810dd_research.md`

## `sources/bcc/libbpf-tools/profile.h`

Purpose: shared ABI/header for both BPF and user-space sides of `profile`.

Important symbols/configuration:
- Limits: `MAX_CPU_NR`, `MAX_ENTRIES`, `MAX_PID_NR`, `MAX_TID_NR`, `TASK_COMM_LEN`.
- `struct key_t`: aggregation key containing `pid`, `user_stack_id`, `kern_stack_id`, and `name`.

Dependencies:
- Used directly by both [`profile.bpf.c`](/home/sansha/Github/learn_compiler/sources/bcc/libbpf-tools/profile.bpf.c) and [`profile.c`](/home/sansha/Github/learn_compiler/sources/bcc/libbpf-tools/profile.c).

Integration role:
- Defines the exact key layout for the `counts` hash map and therefore the user/kernel ABI for aggregation results.

Risks:
- Hardcoded maxima constrain runtime scalability; exceeding CPU/PID/TID capacities requires recompilation.
- `name` in the key increases cardinality; same process/stacks under different `comm` values become separate buckets.

Study notes:
- This header is small but critical: any layout drift would break map key interpretation between BPF and user space.
