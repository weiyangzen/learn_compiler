# Research: sources/bpf-next/drivers/firmware/cirrus/test/cs_dsp_test_callbacks.c

Source group: `group-001292-d1f1119228c1`
Grouped report: `Docs/researches/groups/group-001292-d1f1119228c1_research.md`

## `sources/bpf-next/drivers/firmware/cirrus/test/cs_dsp_test_callbacks.c`
- Purpose: verifies `cs_dsp_client_ops` callback wiring for control lifecycle, run/stop hooks, and watchdog notification across Halo and ADSP2 variants, including cases where callbacks are absent.
- Important fixture state: `struct cs_dsp_test_local` counts each callback invocation and records callback arguments (`passed_ctl[]`, `passed_dsp`). `struct cs_dsp_callbacks_test_param` selects either a fully populated ops table or empty/NULL ops configurations.
- Callback symbols: local callback implementations increment counters and capture passed pointers; `cs_dsp_callback_test_client_ops` populates `control_add`, `control_remove`, `pre_run`, `post_run`, `pre_stop`, `post_stop`, and `watchdog_expired`; `cs_dsp_callback_test_empty_client_ops` intentionally leaves all hooks unset.
- Control callback tests: `cs_dsp_test_ctl_v1_callbacks()` and `cs_dsp_test_ctl_v2_callbacks()` synthesize WMFW algorithm-info blocks with coefficient descriptors, then verify `control_add` fires once per created `cs_dsp_coeff_ctl` and `control_remove` fires on `cs_dsp_remove()`. WMFW v1 coverage uses distinct XM/YM/ZM controls; WMFW v2 coverage uses many same-region controls with incrementing offsets.
- Run/stop tests: `cs_dsp_test_run_stop_callbacks()` powers up firmware, repeatedly runs/stops the DSP, and checks exact callback counts and that the passed `struct cs_dsp *` matches the active instance.
- Watchdog tests: ADSP2 v2 simulates expiry by setting `ADSP2_WDT_TIMEOUT_STS_MASK` in `ADSP2_LOCK_REGION_CTRL` and calling `cs_dsp_adsp2_bus_error()`. Halo uses direct `cs_dsp_halo_wdt_expire()`. Matching “no callbacks” tests verify that missing ops do not crash or spuriously increment counters.
- Setup path: `cs_dsp_callbacks_test_common_init()` creates a dummy device, mock regmap, and XM header, writes the XM header into regmap and WMFW, assigns `dsp->client_ops = param->ops`, initializes via `cs_dsp_adsp2_init()` or `cs_dsp_halo_init()`, and registers `cs_dsp_remove()` cleanup.
- Integration role: this file validates the driver-to-client boundary rather than firmware parsing. It confirms that internal DSP lifecycle events expose stable callback semantics to users of `struct cs_dsp_client_ops`.
- Risks/limitations visible here: tests mainly count invocations and pointer identity, not ordering against low-level hardware/register side effects; the v1/v2 control distinction is exercised via builder behavior, so any mismatch between mock WMFW encoding and real parser expectations could hide issues.
- Study notes: read `cs_dsp_callbacks_test_common_init()` first, then `cs_dsp_test_run_stop_callbacks()` for the simplest hook flow. The suite split shows the intended compatibility map: Halo and ADSP2 rev1/rev2 share run/stop logic, but watchdog behavior is explicitly tested only for Halo and ADSP2 v2.
