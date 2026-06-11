# Research: sources/bpf-next/drivers/staging/rtl8723bs/core/rtw_security.c

Source group: `group-003345-23e865ec4fcd`
Grouped report: `Docs/researches/groups/group-003345-23e865ec4fcd_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/core/rtw_security.c`
- Purpose: software-side 802.11 security implementation for this driver subset: WEP/TKIP/CCMP(AES) payload processing, TKIP Michael MIC, 802.11w BIP verification, and WEP key reinstallation/countermeasure helpers.
- Important symbols: `security_type_str()`, `rtw_wep_encrypt/decrypt()`, TKIP key-mixing `phase1()/phase2()`, `rtw_tkip_encrypt/decrypt()`, CCMP helpers `construct_mic_iv/header*()`, `aes_cipher()/aes_decipher()`, `rtw_aes_encrypt/decrypt()`, `rtw_BIP_verify()`, `omac1_aes_128*()`, `rtw_handle_tkip_countermeasure()`.
- Dependencies/config: Linux CRC32, unaligned access helpers, ARC4 context in `security_priv`, AES helpers from `crypto/aes.h`, many driver macros/types from `drv_types.h` (`GET_TKIP_PN`, `AES_IV`, `_TKIP_`, `_AES_`, `WIFI_MGT_TYPE`, `TXDESC_OFFSET`, etc.). It also depends on station lookup via `rtw_get_stainfo()` and key material stored in `security_priv`/`sta_info`.
- Integration role: `rtw_xmit.c` calls the transmit-side helpers when `pattrib->bswenc` is set; receive path uses decrypt/verify helpers to validate frames before upper-layer handling; CAM/hardware key programming elsewhere complements these software fallbacks.
- Risks: `rtw_wep_decrypt()` computes CRC but never compares it against the received ICV, so integrity failure is not enforced here. `rtw_aes_decrypt()` appears inverted: it returns `_FAIL` when `rtw_get_stainfo()` succeeds, then dereferences `stainfo` in the unicast path if lookup failed. `aes_decipher()` uses a file-static `message[MAX_MSG_SIZE]`, which is not reentrant. The code uses legacy ciphers and many raw pointer/length calculations around headers/IV/MIC, so off-by-one or malformed-frame handling is fragile.
- Study notes: treat TKIP `phase1()/phase2()` and CCMP `aes_cipher()/aes_decipher()` as the main algorithms to trace; BIP uses AES-CMAC/OMAC1 over reconstructed AAD + MMIE, not the CCMP path.
