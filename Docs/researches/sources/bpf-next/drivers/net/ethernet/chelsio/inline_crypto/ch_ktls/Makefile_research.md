# Research: sources/bpf-next/drivers/net/ethernet/chelsio/inline_crypto/ch_ktls/Makefile

Source group: `group-002439-1b3e1d66960f`
Grouped report: `Docs/researches/groups/group-002439-1b3e1d66960f_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/inline_crypto/ch_ktls/Makefile`
Makefile for the kTLS inline offload module.

- Adds the cxgb4 include path and builds `ch_ktls.o` from `chcr_ktls.o`.
- Integration role: mirrors the IPsec build pattern but without the extra crypto-driver include path.
- Risk is low; the main signal is that kTLS shares the Chelsio net driver core rather than the VF driver code shown above.
- Study notes: indicates `chcr_common.h` below is likely shared utility code for kTLS request construction.
