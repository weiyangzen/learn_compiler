# Research: sources/bpf-next/lib/vsprintf.c

Source group: `group-003988-7d48385165d9`
Grouped report: `Docs/researches/groups/group-003988-7d48385165d9_research.md`

## `sources/bpf-next/lib/vsprintf.c`
- Purpose: kernel string formatting/parsing core for `vsnprintf`/`snprintf`/`scnprintf`/`vsprintf`/`sprintf`, binary printf support, and `vsscanf`/`sscanf`.
- Important symbols: `struct printf_spec`, `format_decode()`, `number()`, `pointer()`, `vsnprintf()`, `vbin_printf()`, `bstr_printf()`, `vsscanf()`. Pointer privacy is controlled by `no_hash_pointers`, `hash_pointers_mode`, `kptr_restrict`, `ptr_to_id()`, and `restricted_pointer()`.
- Dependencies/config: very broad kernel dependencies because `%p*` extensions format resources, dentries, clocks, device tree nodes, fwnodes, IP/MAC addresses, UUIDs, time types, flags, symbols, block devices, and Rust `%pA`. `CONFIG_BLOCK`, `CONFIG_KALLSYMS`, `CONFIG_HAVE_CLK`, `CONFIG_OF`, `CONFIG_RUST`, `CONFIG_BINARY_PRINTF` change behavior and exported surface.
- Integration role: this is shared infrastructure for printk-like formatting, proc/sysfs text output, tracing/BPF-adjacent string formats, and scan helpers used across the kernel.
- Risks: security-sensitive pointer handling is easy to misuse; `%p` behavior depends on boot params and privilege checks. Parsing is state-machine based and deliberately aborts on unsupported specifiers, so format/argument desync is a hard failure path. `%pV` recursive formatting and many `%p*` handlers must avoid reentering complex code. The file also mixes architecture-specific fast paths and configuration branches, so subtle regressions can be platform-specific.
- Study notes: read in layers: `format_decode()` -> `number()/string()/pointer()` -> `vsnprintf()` loop -> specialized `%p` helpers -> binary printf / scanf tail. The decimal conversion helpers (`put_dec*`) are performance-critical and optimized differently for 32-bit vs 64-bit.
