# Research: sources/bpf-next/sound/soc/fsl/eukrea-tlv320.c

Source group: `group-004351-7abb84abb872`
Grouped report: `Docs/researches/groups/group-004351-7abb84abb872_research.md`

## `sources/bpf-next/sound/soc/fsl/eukrea-tlv320.c`
Purpose: i.MX machine driver for Eukrea boards using a TLV320AIC23 codec over SSI/I2S, with both DT-aware and legacy machine-detection paths.

Important symbols/configuration: `eukrea_tlv320_hw_params()` sets codec sysclk to a fixed 12 MHz (`CODEC_CLOCK`), programs a 2-slot TDM layout on the CPU DAI, and tries to set the CPU DAI sysclk input. `eukrea_tlv320_dai` describes one I2S link with codec as bitclock/frame master (`SND_SOC_DAIFMT_CBP_CFP`). Probe parses `eukrea,model`, `ssi-controller`, `codec-handle`, and `fsl,mux-int-port` / `fsl,mux-ext-port` from DT when available; otherwise it falls back to hardcoded legacy component names and machine-type checks.

Dependencies/integration: Depends on the TLV320AIC23 codec header, i.MX SSI identifiers, and the i.MX AUDMUX API. Probe configures AUDMUX differently for older v1 hardware versus v2 hardware, using either machine-type checks or DT-compatible-node discovery. It then registers one `snd_soc_card` with the SSI node as both CPU DAI and platform.

Risks: The file mixes modern DT parsing with legacy `machine_is_*` and `of_find_compatible_node()` fallback logic, which makes bring-up behavior highly board-specific. Some calls ignore return values, notably `snd_soc_dai_set_tdm_slot()`, so misconfiguration there would not abort setup. The codec phandle is looked up indirectly from the SSI node’s `codec-handle`, which is unusual and could be fragile across DT schemas.

Study notes: The most relevant parts are the AUDMUX setup branches and the dual DT/non-DT initialization model. This is a board glue layer, not a codec/controller implementation; all real audio transport work lives in the SSI and TLV320 drivers it binds together.
