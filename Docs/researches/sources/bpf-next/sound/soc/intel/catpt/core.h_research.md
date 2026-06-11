# Research: sources/bpf-next/sound/soc/intel/catpt/core.h

Source group: `group-004362-6518db59c98f`
Grouped report: `Docs/researches/groups/group-004362-6518db59c98f_research.md`

## `sources/bpf-next/sound/soc/intel/catpt/core.h`
Central CATPT driver contract: defines `catpt_dev`, `catpt_spec`, IPC state (`catpt_ipc`, `catpt_ipc_msg`), module metadata, and stream runtime objects shared across probe, DSP, loader, IPC, PCM, and sysfs code. Dependencies are local ABI headers `messages.h`/`registers.h` plus Linux DMA/ALSA types; study `catpt_spec`, `catpt_module_type`, `catpt_stream_runtime`, and `CATPT_IPC_RET()` first because they explain silicon-specific layout, power/firmware state, and how positive DSP replies are normalized into Linux errors.
