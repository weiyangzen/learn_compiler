# Research: sources/bpf-next/drivers/usb/typec/tcpm/qcom/qcom_pmic_typec_pdphy.c

Source group: `group-003462-e215f59fba29`
Grouped report: `Docs/researches/groups/group-003462-e215f59fba29_research.md`

## `sources/bpf-next/drivers/usb/typec/tcpm/qcom/qcom_pmic_typec_pdphy.c`
- **Purpose:** Qualcomm PMIC PD PHY backend for TCPM, handling PD message formatting, transmission, RX buffering, and PHY IRQs.
- **Key symbols/config:** `struct pmic_typec_pdphy` stores regmap/base, VDD regulator, IRQ descriptors, work items, and a spinlock for register atomicity. `qcom_pmic_typec_pdphy_pd_transmit_payload()` writes header/payload into PHY buffers and arms transmit with revision-dependent retry count. `qcom_pmic_typec_pdphy_pd_receive()` reads the RX buffer and hands a `pd_message` to TCPM.
- **Dependencies/integration:** Uses raw regmap register blocks, TCPM callbacks (`tcpm_pd_receive`, `tcpm_pd_transmit_complete`, `tcpm_pd_hard_reset`), and separate named platform IRQs for signal/message events.
- **Risks:** TX/RX paths are sensitive to hardware register sequencing; the code explicitly checks for pending RX ownership before TX and uses readback delays when clearing TX control. The IRQ handler ignores some declared virtual IRQs except for logging or no-op, so hardware events outside the handled set may be lost.
- **Study notes:** `pmic_typec_pdphy_reset()` disables then re-enables the PHY around a short sleep, and `start()` only enables IRQs after reset/enable succeeds.
