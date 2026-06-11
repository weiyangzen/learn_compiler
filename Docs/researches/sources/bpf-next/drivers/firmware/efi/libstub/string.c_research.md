# Research: sources/bpf-next/drivers/firmware/efi/libstub/string.c

Source group: `group-001296-1034ce7b47ad`
Grouped report: `Docs/researches/groups/group-001296-1034ce7b47ad_research.md`

## `sources/bpf-next/drivers/firmware/efi/libstub/string.c`
- Purpose: compact string/numeric conversion helpers needed inside the stub.
- Important symbols/config: `strlen`, `strnlen`, `strstr`, `strcmp`, `strncmp`, `simple_strtoull`, `simple_strtol`, optional `strrchr`/`memchr`.
- Dependencies: basic ctype/string/memcmp helpers.
- Integration role: self-hosted libc subset for early EFI code.
- Risks/study notes: `simple_strtoull()` supports base autodetection but only straightforward numeric parsing; optional pieces are gated by `EFI_HAVE_*` and `CONFIG_EFI_PARAMS_FROM_FDT`.
