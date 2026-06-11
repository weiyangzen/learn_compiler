# Research: sources/bpf-next/include/linux/prime_numbers.h

Source group: `group-003803-409e48dcdc53`
Grouped report: `Docs/researches/groups/group-003803-409e48dcdc53_research.md`

## `sources/bpf-next/include/linux/prime_numbers.h`
Purpose: declares prime helpers and iteration macros for kernel code that needs prime-sized tables or sequences. Important pieces are `is_prime_number()`, `next_prime_number()`, `for_each_prime_number()`, and `for_each_prime_number_from()`, where the macros advance by repeatedly calling `next_prime_number(prime)`. Dependencies are minimal (`<linux/types.h>`); the visible risk is termination correctness, explicitly requiring `max < ULONG_MAX` and `from < max`.
