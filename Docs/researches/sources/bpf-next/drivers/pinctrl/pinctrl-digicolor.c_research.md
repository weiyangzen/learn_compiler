# Research: sources/bpf-next/drivers/pinctrl/pinctrl-digicolor.c

Source group: `group-003017-6e57b18f17d1`
Grouped report: `Docs/researches/groups/group-003017-6e57b18f17d1_research.md`

## `sources/bpf-next/drivers/pinctrl/pinctrl-digicolor.c`
- Purpose: Conexant Digicolor pin-mapping driver that exposes per-pin muxing between GPIO and up to three client functions, plus a simple gpiochip implementation.
- Important symbols: `struct dc_pinmap`, `dc_functions[]`, `dc_client_sel()`, `dc_set_mux()`, `dc_pmx_request_gpio()`, and byte-oriented GPIO direction/data helpers built around `GP_CLIENTSEL`, `GP_DRIVE0`, `GP_OUTPUT0`, and `GP_INPUT`.
- Dependencies/integration: platform MMIO driver using pinctrl + gpiolib; pins are generated dynamically as `GP_A0`..`GP_R7`, one group per pin, with pin ranges linking gpiochip numbers back into pinctrl.
- Behavior notes: muxing is encoded as 2-bit selectors in per-collection client-select bytes; GPIO data and direction are handled with per-bank byte registers and a spinlock.
- Risks/study notes: mux writes in `dc_set_mux()` are unlocked while GPIO register writes are locked, so concurrent mux changes could race. The file also explicitly lacks IRQ and pad-config support, so it is only a mux/GPIO transport layer.
