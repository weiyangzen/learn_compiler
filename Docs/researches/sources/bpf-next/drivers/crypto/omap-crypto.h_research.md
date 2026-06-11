# Research: sources/bpf-next/drivers/crypto/omap-crypto.h

Source group: `group-001248-43cfdefd9ef5`
Grouped report: `Docs/researches/groups/group-001248-43cfdefd9ef5_research.md`

## `sources/bpf-next/drivers/crypto/omap-crypto.h`
- Purpose: public interface and flag definitions for the OMAP crypto SG-alignment helper library.
- Important symbols: status codes `OMAP_CRYPTO_NOT_ALIGNED` / `OMAP_CRYPTO_BAD_DATA_LENGTH`, runtime flags `OMAP_CRYPTO_DATA_COPIED` / `OMAP_CRYPTO_SG_COPIED`, and request options such as `OMAP_CRYPTO_FORCE_COPY`, `OMAP_CRYPTO_ZERO_BUF`, `OMAP_CRYPTO_FORCE_SINGLE_ENTRY`.
- Dependencies/integration: included by device drivers like OMAP DES; exposes only `omap_crypto_align_sg()` and `omap_crypto_cleanup()`.
- Risks/study notes: header is thin, but flag bit meanings are part of the ABI between helper and drivers, especially the caller-chosen `flags_shift`.
