# Research: sources/bpf-next/drivers/firmware/efi/fdtparams.c

Source group: `group-001295-769f412f61fb`
Grouped report: `Docs/researches/groups/group-001295-769f412f61fb_research.md`

## `sources/bpf-next/drivers/firmware/efi/fdtparams.c`
- Purpose: extracts EFI system-table and memory-map parameters from device tree for native or Xen-paravirt boot flows.
- Important symbols: `efi_get_fdt_prop()`, `efi_get_fdt_params()`, `dt_params[]`.
- Dependencies: libfdt, OF boot blob `initial_boot_params`, EFI debug flagging.
- Integration role: front door for `efi-init.c` on DT-based platforms.
- Risks: property parsing only handles 4-byte and 8-byte values and saturates 64-bit inputs into 32-bit targets. Missing first property at a matching node makes EFI discovery fail for that path.
