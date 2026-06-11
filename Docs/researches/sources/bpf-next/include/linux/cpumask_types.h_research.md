# Research: sources/bpf-next/include/linux/cpumask_types.h

Source group: `group-003751-f1979879b43a`
Grouped report: `Docs/researches/groups/group-003751-f1979879b43a_research.md`

## `sources/bpf-next/include/linux/cpumask_types.h`
Owns the `struct cpumask` storage definition, `cpumask_bits()`, and the tricky `cpumask_var_t` typedef that becomes either a pointer or a one-element array depending on `CONFIG_CPUMASK_OFFSTACK`. Integration role is low-level type/ABI support for `cpumask.h`; the main risk is copying or taking addresses naively across the two representations.
