# Research: sources/bpf-next/drivers/gpu/drm/bridge/analogix/analogix-i2c-dptx.c

Source group: `group-001614-27c4170704da`
Grouped report: `Docs/researches/groups/group-001614-27c4170704da_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/analogix/analogix-i2c-dptx.c`
- Purpose: shared helper implementing DP AUX transactions over the ANX I2C DPTX register page using regmap.
- Important symbols/configuration: `AUX_WAIT_TIMEOUT_MS`, `AUX_CH_BUFFER_SIZE`, `anx_dp_aux_wait()`, `anx_dp_aux_address()`, and exported `anx_dp_aux_transfer()`.
- Dependencies: regmap, DRM DP AUX message format, local TX_P0 register definitions from `analogix-i2c-dptx.h`.
- Integration role: used by `analogix-anx78xx.c` as the `drm_dp_aux.transfer` backend for DPCD and EDID traffic.
- Risks: reply handling is simplified to unconditional `DP_AUX_I2C_REPLY_ACK` after success, so native-vs-I2C reply semantics are not preserved; only 16-byte payloads are supported; timeout/error reporting is coarse and polling-based.
- Study notes: address-only AUX transfers are supported through `SP_ADDR_ONLY`; writes preload the hardware buffer, reads fetch it afterward.
