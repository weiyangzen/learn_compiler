# Research: sources/bpf-next/tools/gpio/gpio-utils.h

Source group: `group-004418-55b691e52b68`
Grouped report: `Docs/researches/groups/group-004418-55b691e52b68_research.md`

## `sources/bpf-next/tools/gpio/gpio-utils.h`
- Public helper header for the GPIO tools. It declares the request/get/set/release APIs and provides inline bit operations over `__u64` masks used by `struct gpio_v2_line_values`.
- Important symbols: `check_prefix()`, `gpiotools_set_bit()`, `gpiotools_change_bit()`, `gpiotools_test_bit()`, and `gpiotools_assign_bit()`. It depends on `<linux/types.h>` and kernel bit macros such as `_BITULL`.
- Study note: this header is the narrow utility layer that keeps tool code mostly focused on argument parsing and output formatting. ABI sensitivity comes from matching the v2 GPIO UAPI layout.
