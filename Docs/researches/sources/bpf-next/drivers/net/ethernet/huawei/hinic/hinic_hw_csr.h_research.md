# Research: sources/bpf-next/drivers/net/ethernet/huawei/hinic/hinic_hw_csr.h

Source group: `group-002469-5f7d2045cdc1`
Grouped report: `Docs/researches/groups/group-002469-5f7d2045cdc1_research.md`

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic/hinic_hw_csr.h`
- **Purpose:** Central register-offset map for the device CSR space: function attributes, DMA attributes, PPF election, API-CMD chains, MSI-X, and AEQ/CEQ MMIO locations.
- **Important symbols/config:** Base/stride macros like `HINIC_CSR_API_CMD_*`, `HINIC_CSR_MSIX_*`, `HINIC_CSR_AEQ_*`, and `HINIC_CSR_CEQ_*` define the MMIO contract used throughout the driver.
- **Dependencies/integration:** Consumed by `hinic_hw_if.c` for basic HW state, `hinic_hw_eqs.c` for EQ page/control programming, and mailbox/API command code for CSR mailbox/API-CMD offsets.
- **Risks:** Pure macro file, so mistakes propagate silently; most offsets are hard-coded and effectively form the hardware ABI.
- **Study notes:** This file is best read alongside the bitfield helpers in `hinic_hw_if.h` and `hinic_hw_eqs.h`.
