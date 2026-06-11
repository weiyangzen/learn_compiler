# Research: sources/bpf-next/drivers/crypto/rockchip/Makefile

Source group: `group-001248-43cfdefd9ef5`
Grouped report: `Docs/researches/groups/group-001248-43cfdefd9ef5_research.md`

## `sources/bpf-next/drivers/crypto/rockchip/Makefile`
- Purpose: build composition for the Rockchip crypto driver.
- Important configuration: always links `rk3288_crypto.o`, `rk3288_crypto_skcipher.o`, and `rk3288_crypto_ahash.o` into `rk_crypto.o`.
- Integration role: indicates the Rockchip driver is split into shared probe/core plus separate skcipher and ahash implementations.
- Risks/study notes: no conditional subfeatures here; all listed pieces build whenever `CONFIG_CRYPTO_DEV_ROCKCHIP` is enabled.
