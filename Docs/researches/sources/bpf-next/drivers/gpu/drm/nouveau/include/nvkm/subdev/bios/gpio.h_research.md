# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/bios/gpio.h

Source group: `group-001733-554ecf054b1f`
Grouped report: `Docs/researches/groups/group-001733-554ecf054b1f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/bios/gpio.h`
GPIO function table definitions from BIOS. It enumerates function tags (panel power, fan, VID lines, alerts, etc.), logical direction/value flags, and `dcb_gpio_func` fields including a `param` that influences PWM-capable lines. Integration role is mapping logical board functions onto physical GPIOs. Risk is that `param` semantics are partly comment-defined, not type-enforced.
