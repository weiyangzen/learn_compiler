# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/clk/gk20a_devfreq.h

Source group: `group-001747-05858d91267b`
Grouped report: `Docs/researches/groups/group-001747-05858d91267b_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/clk/gk20a_devfreq.h`
Small config-gated interface for devfreq helpers. Under `CONFIG_PM_DEVFREQ` it exports init/suspend/resume; otherwise it provides no-op stubs so clk backends compile without PM support. Visible risk: the fallback `gk20a_devfreq_resume()` stub takes `struct device dev` instead of `struct device *dev`, which is an API/signature mismatch if that branch is compiled.
