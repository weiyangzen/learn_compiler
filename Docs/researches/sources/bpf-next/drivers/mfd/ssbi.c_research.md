# Research: sources/bpf-next/drivers/mfd/ssbi.c

Source group: `group-002295-3c82317d6a9a`
Grouped report: `Docs/researches/groups/group-002295-3c82317d6a9a_research.md`

## `sources/bpf-next/drivers/mfd/ssbi.c`
**Purpose:** Qualcomm SSBI/SSBI2/PMIC-arbiter bus controller core that exports byte read/write helpers and populates OF children. **Key symbols:** controller-type enum, read/write backends for direct SSBI vs PMIC arbiter, exported `ssbi_read()` / `ssbi_write()`, DT property `qcom,controller-type`. **Dependencies/integration:** platform MMIO driver; children use the exported API against the parent `struct device`. **Risks/study notes:** all transfers busy-wait with microsecond polling and a short fixed timeout; controller mode is selected entirely from a string DT property; spinlock serializes bus access but makes the API unsuitable for long sleeps.
