# Research: sources/bpf-next/drivers/nvmem/qcom-spmi-sdam.c

Source group: `group-002938-09f6b64b08d6`
Grouped report: `Docs/researches/groups/group-002938-09f6b64b08d6_research.md`

## `sources/bpf-next/drivers/nvmem/qcom-spmi-sdam.c`
Purpose: read-write NVMEM provider for Qualcomm SPMI Shared Direct Access Memory.

Important symbols: `sdam_is_valid()` constrains accesses to the shared memory window or trigger registers; `sdam_is_ro()` blocks writes spanning metadata registers; `sdam_read()` / `_write()` map provider offsets through a parent regmap with a DT-provided base.

Dependencies/integration: platform child under a regmap-capable parent, legacy fixed OF cells, byte-stride provider named `spmi_sdam`.

Risks/study notes: logical offsets are SDAM-local, not raw parent-regmap offsets. Write protection is software-enforced for a small read-only register set. Reported size comes from on-chip `SDAM_SIZE` multiplied by 32.
