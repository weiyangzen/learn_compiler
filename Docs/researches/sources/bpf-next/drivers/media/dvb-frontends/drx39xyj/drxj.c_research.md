# Research: sources/bpf-next/drivers/media/dvb-frontends/drx39xyj/drxj.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/media/dvb-frontends/drx39xyj/drxj.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/media/dvb-frontends/drx39xyj/drxj.c/chunk-28549b3dea1b-00001-of-00002_research.md` |
| 2 | 262144-357806 | `Docs/researches/chunks/sources/bpf-next/drivers/media/dvb-frontends/drx39xyj/drxj.c/chunk-28549b3dea1b-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-28549b3dea1b-00001-of-00002`

## `sources/bpf-next/drivers/media/dvb-frontends/drx39xyj/drxj.c`

Partial chunk of the DRXJ/DRX39xx DVB frontend driver implementation. It is hardware-control-heavy C code for a Micronas/Trident DRX39xx demodulator, centered on register access, I2C transport, host-interface commands, device capability detection, MPEG TS output setup, UIO/pin control, AGC, ADC sync, and visible 8VSB/QAM datapath setup.

Important symbols/configuration:
- Firmware name: `DRX39XX_MAIN_FIRMWARE` = `dvb-fe-drxj-mc-1.0.8.fw`.
- Default demod setup: `drxj_data_g`, `drxj_default_addr_g`, `drxj_default_comm_attr_g`, `drxj_default_demod_g`, `drxj_default_aud_data_g`.
- Core bus access: `drxbsp_i2c_write_read()`, `drxdap_fasi_read_block()`, `drxdap_fasi_write_block()`, 16/32-bit register helpers, and audio-token-ring wrappers.
- Host interface: `struct drxj_hi_cmd`, `hi_command()`, `hi_cfg_command()`, `init_hi()`.
- SCU command path: `scu_command()`, `drxj_dap_scu_atomic_read_write_block()`, atomic SCU read/write helpers.
- Frontend datapath setup: `set_frequency()`, `init_agc()`, `set_agc_rf()`, `set_agc_if()`, `set_iqm_af()`, `set_vsb()`, `set_qam()`, and constellation-specific `set_qam16/32/64/128/256()`.
- Quality helpers visible here include VSB BER/PER/MER helpers and QAM measurement configuration.
- Many hardcoded register values, tables, timing constants, and filter taps are embedded directly in this file.

Dependencies:
- Linux kernel headers: module, firmware, init, string, slab, div64.
- DVB frontend API: `<media/dvb_frontend.h>`.
- Local register/API headers: `drx39xxj.h`, `drxj.h`, `drxj_map.h`, `drx_driver_version.h`.
- Depends extensively on register-map macros such as `SIO_*`, `IQM_*`, `FEC_*`, `QAM_*`, `VSB_*`, `SCU_*`, and DAP address helpers.

Integration role:
- Bridges Linux I2C transactions to the DRXJ register protocol.
- Configures host-interface command handling and I2C bridge behavior for tuner access.
- Detects chip variant capabilities from hardware registers and configures feature flags such as LNA, NTSC/BTSC, OOB, SMA, GPIO, and IRQN.
- Programs MPEG transport stream output pins, format, clocking, inversion, RS-byte behavior, and TEI handling.
- Sets up demodulation paths for ATSC 8VSB and QAM Annex A/B/C, including AGC, frequency shifting, ADC synchronization, equalizer/filter coefficients, SCU commands, and FEC activation.

Risks and notable issues visible in this chunk:
- `drxbsp_i2c_write_read()` returns `0` when `state->i2c == NULL`, despite logging an error; that can mask a fatal transport failure.
- `drxj_dap_atomic_read_reg32()` returns `0` when `drxj_dap_atomic_read_write_block()` returns a negative error, hiding failures.
- `drxdap_fasi_read_reg16()` and `drxdap_fasi_read_reg32()` populate output data even if the underlying read failed, using stack buffer contents.
- `ctrl_set_uio_cfg()` and `ctrl_uio_write()` can return early after enabling the protected pad-register write key, without always clearing `SIO_TOP_COMM_KEY__A`.
- `init_agc()` appears to apply IF AGC polarity by modifying `agc_rf` again rather than `agc_if`.
- Fixed-point helpers such as `frac28()` assume nonzero denominators; some callers validate, but not all validation is local to the helper.
- The code relies on many magic register values and timing thresholds, so hardware regressions are hard to reason about without register documentation.

Study notes:
- Start with the access stack: `drxbsp_i2c_write_read()` -> FASI block/register helpers -> DRXJ audio/SCU atomic wrappers.
- Then follow initialization: capability detection, `init_hi()`, power-up, MPEG output setup.
- For signal acquisition, compare `set_vsb()` and `set_qam()`; both stop/reset blocks, program IQM/FEC/demod registers, configure AGC, enable MPEG output, then start SCU/demod execution.
- Treat this chunk as partial: `qam64auto()` is cut off, and exported frontend operations or module registration are not visible here.

### Chunk 2: `chunk-28549b3dea1b-00002-of-00002`

## `sources/bpf-next/drivers/media/dvb-frontends/drx39xyj/drxj.c`

This chunk implements major runtime control paths for the Micronas DRX39xxj DVB frontend: QAM channel acquisition, signal statistics, ATV/OOB power/configuration, frontend standard/channel selection, firmware upload/verify, and Linux DVB frontend callbacks.

Important symbols include `set_qam_channel()`, `qam256auto()`, `ctrl_get_qam_sig_quality()`, `ctrl_set_channel()`, `ctrl_lock_status()`, `ctrl_set_standard()`, `ctrl_power_mode()`, `drxj_open()`, `drx_ctrl_u_code()`, `drx39xxj_attach()`, and the exported `drx39xxj_ops`. Most hardware interaction goes through register helpers such as `drxj_dap_read_reg16()`, `drxj_dap_write_reg16()`, `drxdap_fasi_write_block()`, `drxdap_fasi_read_block()`, and SCU command dispatch via `scu_command()`.

The QAM path supports Annex B QAM64/QAM256 and auto-detection, with mirror handling and lock polling. `set_qam_channel()` validates constellation/standard combinations, programs QAM settings through `set_qam()`, and tries QAM256 before QAM64 for Annex B auto mode. `qam256auto()` polls demod lock, reads CNR via `ctrl_get_qam_sig_quality()`, and may flip spectrum when mirror mode is automatic.

Signal reporting integrates with DVBv5 stats in `dtv_frontend_properties`. `get_sig_strength()` derives relative strength from IF/RF AGC registers. `ctrl_get_qam_sig_quality()` reads RS, MER, Viterbi, and packet error counters and fills `pre_bit_count`, `pre_bit_error`, `post_bit_count`, `post_bit_error`, `block_error`, and `cnr`. `ctrl_sig_quality()` dispatches between VSB and QAM statistics and is called from `drx39xxj_read_status()`.

Power and mode control are centralized in `ctrl_power_mode()`, `ctrl_set_standard()`, and standard-specific power-down helpers. `drxj_reset_mode()` seeds default AGC/PGA/pre-SAW state depending on LNA presence. ATV and OOB blocks are also visible: `power_down_atv()`, `power_down_aud()`, `set_orx_nsu_aox()`, and `ctrl_set_oob()` configure or stop analog/OOB datapaths, including many hard-coded register thresholds and filter coefficients.

Firmware handling uses Linux `request_firmware()`. `drx_ctrl_u_code()` validates the firmware magic/block count, optionally calls `drx_check_firmware()`, checks per-block CRC with `drx_u_code_compute_crc()`, uploads blocks to device memory, or verifies by reading blocks back. Firmware metadata is extracted from auxiliary version blocks and stored in `DRX_ATTR_MCRECORD(demod)`.

The Linux DVB integration appears in `drx39xxj_attach()` and `drx39xxj_ops`. Attach allocates state, clones default demod/address/common/ext attribute structures, assigns firmware name `DRX39XX_MAIN_FIRMWARE`, opens the device, initializes stat lengths/scales, and returns a `dvb_frontend`. Supported delivery systems are `SYS_ATSC` and `SYS_DVBC_ANNEX_B`; capabilities advertise QAM64, QAM256, and 8VSB.

Risks and study notes:
- Many hardware sequences depend on exact register ordering, magic values, and SCU state transitions; changes require hardware/firmware knowledge.
- `ctrl_get_qam_sig_quality()` reuses variables `e` and `m` across calculations, then later uses `e` for bit count updates; this deserves careful review because the active exponent depends on the latest calculation path.
- Firmware block parsing in `drx_ctrl_u_code()` lacks the same explicit end-of-file checks present in `drx_check_firmware()` while iterating upload/verify blocks.
- Several counters are read non-atomically, and the code explicitly notes RS error fields may contain unrelated measurement periods.
- `drx39xxj_set_powerstate()` returns `0` even when `ctrl_power_mode()` fails, after logging the failure.
- The driver heavily mutates cached frontend stats and accumulates counter values with `+=`; consumers should understand that values are cumulative after each status read.
