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
