# Research: sources/bpf-next/arch/s390/include/asm/boot_data.h

Source group: `group-000864-627d92b06490`
Grouped report: `Docs/researches/groups/group-000864-627d92b06490_research.md`

## `sources/bpf-next/arch/s390/include/asm/boot_data.h`
Purpose/role: declares early boot globals and helper logic for the boot ring buffer and boot-debug filtering. Key helpers are `boot_rb_foreach()`, `bootdebug_filter_match()`, and `skip_timestamp()`.

Dependencies/integration: used by early boot logging/debug code; it references IPL metadata and command-line storage. Study note: the filter is prefix-based on comma-separated tokens, and ring-buffer iteration intentionally walks from the wrap point first.
