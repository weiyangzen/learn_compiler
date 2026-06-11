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
