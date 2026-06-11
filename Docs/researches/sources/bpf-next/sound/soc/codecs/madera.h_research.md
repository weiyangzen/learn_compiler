# Research: sources/bpf-next/sound/soc/codecs/madera.h

Source group: `group-004291-da3d8074392e`
Grouped report: `Docs/researches/groups/group-004291-da3d8074392e_research.md`

## `sources/bpf-next/sound/soc/codecs/madera.h`
- Purpose: public internal header for the shared Madera codec layer. It defines clock/FLL IDs, rate-domain group IDs, core private data structures, register-control helper macros, exported control declarations, and the function prototypes used by chip-specific codec drivers.
- Important symbols/configuration: `struct madera_priv` is the main runtime state holder with ADSP objects, clock frequencies, DAI state, TDM settings, rate-domain reference counts, and the `rate_lock`. `struct madera_fll` and `struct madera_fll_cfg` model FLL state/configuration. Macros such as `MADERA_MUX_ENUMS`, `MADERA_MIXER_WIDGETS`, `MADERA_DSP_ROUTES`, `MADERA_RATE_ENUM`, `MADERA_EQ_CONTROL`, and `MADERA_LHPF_CONTROL` generate standard ASoC controls/routes around the tables exported from `madera.c`.
- Dependencies: includes ALSA SoC core, platform-data definitions from `sound/madera-pdata.h`, and ADSP support from local `wm_adsp.h`. Many constants correspond directly to register values defined elsewhere in the MFD/register headers.
- Integration role: this is the contract surface for the common implementation. Other codec source files can instantiate MUXes/routes, use the exported TLV/enums, call common init/clock/FLL helpers, and register notifiers against the underlying `struct madera`.
- Risks: the macro layer is dense and assumes exact array sizes and naming patterns; misuse can silently create incorrect controls/routes. Numeric IDs for domain groups, clocks, and FLL sources are part of the internal ABI between helpers in `madera.c` and callers, so drift here would break runtime mapping logic.
- Study notes: read this header alongside `madera.c`. Most fields in `struct madera_priv` are actively mutated by the event handlers and DAI ops, and the macros explain how the huge mixer source tables in the C file become repeated ASoC widgets without hand-written boilerplate.
