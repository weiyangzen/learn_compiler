# Research: sources/bpf-next/drivers/net/wireless/intel/ipw2x00/libipw_crypto_ccmp.c

Source group: `group-002795-8400d14b2088`
Grouped report: `Docs/researches/groups/group-002795-8400d14b2088_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/ipw2x00/libipw_crypto_ccmp.c`
Purpose: host-side CCMP/AES-CCM MPDU encryption/decryption implementation for `libipw`.
Important symbols/configuration: `struct libipw_ccmp_data`; constants `CCMP_HDR_LEN`, `CCMP_MIC_LEN`, `CCMP_TK_LEN`; `ccmp_init_iv_and_aad`; replay check on PN; crypto ops table `libipw_crypt_ccmp`.
Dependencies: Linux AEAD crypto API (`ccm(aes)`), `ieee80211_hdr`, skb scatterlists, `libipw.h`.
Integration role: provides `encrypt_mpdu`/`decrypt_mpdu`, key set/get, and stats printing through the generic crypto registry; used when WEXT config selects CCMP.
Risks/study notes: nonce/AAD construction must match 802.11 CCMP exactly; replay protection updates RX PN only after successful decrypt; code assumes enough skb head/tailroom and manipulates headers with `memmove`; no MSDU-stage hooks are used, so MIC/authentication is entirely MPDU/AEAD based.
