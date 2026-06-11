# Research: sources/bpf-next/arch/powerpc/include/asm/opal.h

Source group: `group-000814-46ed0777147e`
Grouped report: `Docs/researches/groups/group-000814-46ed0777147e_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/opal.h`
- Purpose: C-callable OPAL firmware wrapper declarations and higher-level helper APIs.
- Important symbols/config: prototypes for nearly every OPAL token, async token/message helpers, notifier registration, subsystem init hooks, scatter-gather helpers, and lightweight utilities like `opal_get_async_rc()`.
- Dependencies/integration: layers on top of `opal-api.h`, OF discovery, notifier chains, console, error logging, sensor, flash, XIVE, and reboot/power control subsystems.
- Risks/study notes: this is declaration-heavy but integration-dense; most interfaces pass firmware-endian buffers, async tokens, or firmware-owned IDs, so users must respect the firmware ABI from `opal-api.h`.
