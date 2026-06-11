# Research: sources/bpf-next/drivers/crypto/xilinx/zynqmp-aes-gcm.c

Source group: `group-001252-41a727f607c9`
Grouped report: `Docs/researches/groups/group-001252-41a727f607c9_research.md`

## `sources/bpf-next/drivers/crypto/xilinx/zynqmp-aes-gcm.c`
Provides GCM-AES AEAD offload for ZynqMP and Versal platforms through platform-firmware PM APIs, with plain-key and hardware-key (`paes`) variants and software fallback transforms for unsupported cases. Core pieces are the two hardware backends (`zynqmp_aes_aead_cipher()` and `versal_aes_aead_cipher()`), setkey/authsize logic, fallback gating (`zynqmp_fallback_check()` / `versal_fallback_check()`), engine dispatch, and the algorithm tables selected by `xlnx_get_crypto_dev_data()`. Study notes: ZynqMP hardware path only accepts a narrow subset (no AAD, 256-bit KUP key, word-aligned sizes), Versal supports richer AAD handling, and a visible risk is that non-16-byte authsizes are only forced to fallback on decrypt, so encrypt capability vs. tag-size handling deserves scrutiny.
