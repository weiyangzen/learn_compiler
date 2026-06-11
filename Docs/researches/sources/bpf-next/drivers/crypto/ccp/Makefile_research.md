# Research: sources/bpf-next/drivers/crypto/ccp/Makefile

Source group: `group-001229-cbda9783449b`
Grouped report: `Docs/researches/groups/group-001229-cbda9783449b_research.md`

## `sources/bpf-next/drivers/crypto/ccp/Makefile`
Purpose: object composition for CCP/SP/PSP and crypto modules. Important symbols: `ccp-objs`, conditional additions for `CONFIG_CRYPTO_DEV_SP_CCP`, `CONFIG_CRYPTO_DEV_SP_PSP`, `CONFIG_CRYPTO_DEV_CCP_DEBUGFS`, `CONFIG_PCI_TSM`, and `ccp-crypto-objs`. Integration role: shows module split: `ccp.o` is device/PSP core, `ccp-crypto.o` is crypto API registration plus algorithm files. Study notes: crypto frontend is a separate module from hardware driver, so runtime presence checks (`ccp_present()`) matter.
