# Research: sources/bpf-next/drivers/gpio/gpio-shared-proxy.c

Source group: `group-001313-3b06f0254741`
Grouped report: `Docs/researches/groups/group-001313-3b06f0254741_research.md`

## `sources/bpf-next/drivers/gpio/gpio-shared-proxy.c`
- Purpose: auxiliary-bus proxy exposing one shared GPIO descriptor as a synthetic gpiochip while arbitrating multiple users with vote-counted “high” semantics.
- Important symbols/config: `gpio_shared_proxy_data`, `gpio_shared_proxy_set_unlocked()`, `shared_desc->highcnt/usecnt/cfg`, per-proxy `voted_high`.
- Dependencies/integration: depends on `gpiolib-shared.h` and `devm_gpiod_shared_get()`, registers a one-line gpiochip, switches between sleeping/non-sleeping ops based on the underlying descriptor.
- Risks: multiple users can conflict on direction/configuration; the driver warns and may refuse direction changes when the line is already owned in the opposite mode; effective output state is reference-counted, not per-user.
- Study notes: when the last high vote drops, the underlying line is actually driven low; when there is only one user, direction changes bypass the voting restrictions.
