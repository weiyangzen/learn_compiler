# Research: sources/bpf-next/drivers/video/console/Kconfig

Source group: `group-003476-9a2bde1f6ae6`
Grouped report: `Docs/researches/groups/group-003476-9a2bde1f6ae6_research.md`

## `sources/bpf-next/drivers/video/console/Kconfig`
Purpose: Kconfig menu for console display backends under `drivers/video/console`. It controls whether VGA, MDA, Newport, STI, dummy console, and framebuffer console support are built, plus several framebuffer-console behaviors.

Important symbols/config: `VGA_CONSOLE`, `MDA_CONSOLE`, `DUMMY_CONSOLE`, `FRAMEBUFFER_CONSOLE`, `FRAMEBUFFER_CONSOLE_LEGACY_ACCELERATION`, `FRAMEBUFFER_CONSOLE_DEFERRED_TAKEOVER`, `FRAMEBUFFER_CONSOLE_ROTATION`, and `STI_CONSOLE`. The file also defines dummy-console geometry defaults via `CONFIG_DUMMY_CONSOLE_COLUMNS/ROWS`.

Dependencies/integration role: encodes arch dependencies and selects helper subsystems like `FONT_SUPPORT`, `CRC32`, `VT_HW_CONSOLE_BINDING`, and `APERTURE_HELPERS`. These symbols directly drive object selection in the local Makefile and change runtime console takeover behavior.

Risks/study notes: deferred takeover only exists for built-in fbdev (`FB=y`) plus dummy console, so it is a compile-time policy choice, not just a runtime switch. `FRAMEBUFFER_CONSOLE_DETECT_PRIMARY` and rotation are opt-in and can materially change which device gets console ownership.
