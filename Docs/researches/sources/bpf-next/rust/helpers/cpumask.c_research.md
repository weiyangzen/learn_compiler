# Research: sources/bpf-next/rust/helpers/cpumask.c

Source group: `group-004161-499f9bde8fc7`
Grouped report: `Docs/researches/groups/group-004161-499f9bde8fc7_research.md`

## `sources/bpf-next/rust/helpers/cpumask.c`
Purpose: Exposes common cpumask operations and allocation helpers to Rust.

Important symbols/configuration: set/clear/test/copy/weight/allocation helpers; `free_cpumask_var` only under `!CONFIG_CPUMASK_OFFSTACK`.

Dependencies/integration: Wraps `linux/cpumask.h`.

Risks: `cpumask_var_t` allocation/free rules depend on config. Rust abstractions must encode that ownership distinction correctly.

Study notes: Good candidate to compare against higher-level Rust wrappers if studying ergonomics.
