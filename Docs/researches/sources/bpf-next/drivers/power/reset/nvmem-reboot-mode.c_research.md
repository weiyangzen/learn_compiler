# Research: sources/bpf-next/drivers/power/reset/nvmem-reboot-mode.c

Source group: `group-003099-cc195153bada`
Grouped report: `Docs/researches/groups/group-003099-cc195153bada_research.md`

## `sources/bpf-next/drivers/power/reset/nvmem-reboot-mode.c`
Purpose: reboot-mode backend that stores the selected reboot magic in an NVMEM cell.

Important symbols/config: `nvmem_reboot_mode_write()` reads the cell once to determine storage width, rejects widths larger than `unsigned int`, then writes `magic` using that cell width; probe expects a cell named `"reboot-mode"`.

Dependencies/integration: `reboot-mode` core library and NVMEM consumer API.

Risks/study notes: the cell width determines how many bytes of `magic` are written, so DT/storage layout must match the intended encoding.
