# Research: sources/bpf-next/drivers/crypto/hisilicon/hpre/hpre.h

Source group: `group-001234-f2f631e2896f`
Grouped report: `Docs/researches/groups/group-001234-f2f631e2896f_research.md`

## `sources/bpf-next/drivers/crypto/hisilicon/hpre/hpre.h`
- Purpose: shared HPRE driver header defining device-private structures, SQE format, debugfs bookkeeping, algorithm type values, and exported local prototypes.
- Important symbols/config:
  - `struct hpre` wraps `struct hisi_qm`.
  - `struct hpre_sqe` is the hardware submission format; `HPRE_SQE_SIZE` is derived from it.
  - Algorithm types include RSA/DH/ECC opcodes (`enum hpre_alg_type`), and queue-type split `HPRE_V2_ALG_TYPE` vs `HPRE_V3_ECC_ALG_TYPE`.
  - Debug infra types: `struct hpre_debug`, `struct hpre_dfx`, `struct hpre_debugfs_file`.
  - Capability enums (`enum hpre_cap_table_type`) align with capability register tables queried in `hpre_main.c`.
- Dependencies:
  - Depends on `linux/hisi_acc_qm.h` for QM core types.
- Integration role:
  - Central ABI between `hpre_main.c` and `hpre_crypto.c`; crypto code uses `hpre_create_qp()`, `hpre_check_alg_support()`, and algorithm register helpers declared here.
- Risks:
  - `struct hpre_sqe` layout is hardware-facing; any field/order/size drift would break device ABI.
  - The header exposes many cross-file enums whose ordering must stay synchronized with debugfs arrays and capability tables.
- Study notes:
  - The split between controller debug files and DFX counters is explicit; that makes `hpre_main.c` easier to read when following debugfs setup.
