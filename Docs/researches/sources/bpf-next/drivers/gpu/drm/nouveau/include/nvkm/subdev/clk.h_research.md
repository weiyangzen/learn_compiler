# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/clk.h

Source group: `group-001733-554ecf054b1f`
Grouped report: `Docs/researches/groups/group-001733-554ecf054b1f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/clk.h`
Clock-management subdevice. It defines many clock domains, cstate/pstate structures, domain descriptors, and `struct nvkm_clk` state including user/perf/display requests, boost mode, work/wait plumbing, and legacy PLL helpers. Integration role is central dynamic reclocking policy fed by BIOS tables and thermal/power inputs. Risks are cross-domain coordination and the many overlapping state sources (`ustate`, `astate`, `dstate`, temperature, boost).
