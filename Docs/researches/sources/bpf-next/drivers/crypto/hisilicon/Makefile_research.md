# Research: sources/bpf-next/drivers/crypto/hisilicon/Makefile

Source group: `group-001234-f2f631e2896f`
Grouped report: `Docs/researches/groups/group-001234-f2f631e2896f_research.md`

## `sources/bpf-next/drivers/crypto/hisilicon/Makefile`
- Purpose: build orchestration for the HiSilicon crypto subtree.
- Important symbols/config:
  - Directory objects are conditionally included by config: `hpre/`, `sec/`, `sec2/`, `zip/`, `trng/`.
  - Common queue-manager module is `hisi_qm.o` built from `qm.o sgl.o debugfs.o`.
- Dependencies:
  - Tied directly to the Kconfig symbols above.
- Integration role:
  - Shows that `debugfs.c` belongs to the shared `hisi_qm` support layer, not to any one accelerator.
- Risks:
  - None in logic, but object composition matters when tracing exported symbols: anything in `debugfs.c` is linked into `hisi_qm.o`.
- Study notes:
  - The HPRE driver is a separate module directory; its local `Makefile` further splits control-plane and crypto-algorithm code.
