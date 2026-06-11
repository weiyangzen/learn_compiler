# Research: sources/bpf-next/rust/helpers/binder.c

Source group: `group-004161-499f9bde8fc7`
Grouped report: `Docs/researches/groups/group-004161-499f9bde8fc7_research.md`

## `sources/bpf-next/rust/helpers/binder.c`
Purpose: Rust helpers for Binder-adjacent list-LRU walking and task-work init.

Important symbols/configuration: `rust_helper_list_lru_count`, `rust_helper_list_lru_walk`, `rust_helper_init_task_work`.

Dependencies/integration: Depends on `linux/list_lru.h` and `linux/task_work.h`; likely intended for Rust Binder support mentioned elsewhere.

Risks: Callback-driven APIs (`list_lru_walk_cb`, task-work functions) cross the Rust/C boundary and need exact calling-convention and lifetime discipline.

Study notes: Even though file name is Binder-specific, the helpers are generic kernel facilities currently needed by Binder Rust code.
