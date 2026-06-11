# Research: sources/bpf-next/include/linux/firmware/imx/dsp.h

Source group: `group-003756-4d8288c50e83`
Grouped report: `Docs/researches/groups/group-003756-4d8288c50e83_research.md`

## `sources/bpf-next/include/linux/firmware/imx/dsp.h`
- Purpose: NXP i.MX DSP IPC abstraction over mailbox channels.
- Important symbols: `DSP_MU_CHAN_NUM`, `struct imx_dsp_chan`, `struct imx_dsp_ops`, `struct imx_dsp_ipc`, simple private-data accessors, and channel/doorbell functions.
- Dependencies/integration: mailbox framework plus device model; host<->DSP communication is modeled as four MU channels.
- Risks/study notes: feature is config-gated by `CONFIG_IMX_DSP`; disabled builds return `-ENOTSUPP` or `ERR_PTR(-EOPNOTSUPP)`. The ops split request vs reply handling, so callers must map channel indices consistently.
