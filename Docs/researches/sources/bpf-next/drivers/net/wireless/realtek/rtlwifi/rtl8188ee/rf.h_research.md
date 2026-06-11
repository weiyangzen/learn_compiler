# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8188ee/rf.h

Source group: `group-002864-a5fd2c254301`
Grouped report: `Docs/researches/groups/group-002864-a5fd2c254301_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8188ee/rf.h`
- Purpose: small public interface for the 8188EE RF6052 implementation.
- Important symbols: `RF6052_MAX_TX_PWR` and prototypes for bandwidth, CCK power, OFDM power, and RF config entrypoints.
- Dependencies/integration: included by higher PHY/HAL code that needs to drive RF init or retune operations.
- Risks/study notes: thin header; most semantics live in `rf.c`. The include guard names still reference `RTL92C`, showing reuse from older Realtek families.
