## Eurocad

Eurorack components and footprints for KiCad.

### Components

- [Eurorack 2x5 Power Header](http://www.doepfer.de/a100_man/a100t_e.htm)
- [HT16K33](https://cdn-shop.adafruit.com/datasheets/ht16K33v110.pdf)
- [LP4OA1PBCT](http://datasheet.elcodis.com/pdf/19/45/194534/lp4oa1pbctr.pdf)
- [MCP23017](https://cdn-shop.adafruit.com/datasheets/mcp23017.pdf)
- [PJ301M-12](https://www.thonk.co.uk/wp-content/uploads/2014/02/Thonkiconn_Jack_Datasheet.pdf)
- [SN74HC165](http://www.ti.com/lit/ds/symlink/sn74hc165.pdf)
- [SN74HC595](http://www.ti.com/lit/ds/symlink/sn74hc595.pdf)
- [TLC5925](http://www.ti.com/lit/ds/symlink/tlc5925.pdf)
- [TL1105SPF250Q](http://spec_sheets.e-switch.com/specs/J100206.pdf)
- [B3W9](http://www.mouser.com/ds/2/307/en-b3w-9-11824.pdf)
- [RGBLED10mm](https://cdn-shop.adafruit.com/datasheets/FLR-100WAS-RGB.pdf)
- [BA56](http://www.kingbrightusa.com/images/catalog/SPEC/BA56-12SRWA.pdf)
- [7805](https://www.sparkfun.com/datasheets/Components/LM7805.pdf)
- 2x8 0.1" Pin Header
- 2x5 0.1" Pin Header
- 2x4 0.1" Pin Header

### Footprints

- [LP4OA1PBCT](http://datasheet.elcodis.com/pdf/19/45/194534/lp4oa1pbctr.pdf)
- [PJ301M-12](https://www.thonk.co.uk/wp-content/uploads/2014/02/Thonkiconn_Jack_Datasheet.pdf)
- [TL1105SPF250Q](http://spec_sheets.e-switch.com/specs/J100206.pdf)
- [B3W9](http://www.mouser.com/ds/2/307/en-b3w-9-11824.pdf)
- [Alpha9mmPot](https://www.thonk.co.uk/documents/alpha/9mm/Alpha%209mm%20Vertical%20-%20Linear%20Taper%20B1M.pdf)
- [RGBLED10mm](https://cdn-shop.adafruit.com/datasheets/FLR-100WAS-RGB.pdf)
- [BA56](http://www.kingbrightusa.com/images/catalog/SPEC/BA56-12SRWA.pdf)
- [DC_JACK](https://www.sparkfun.com/datasheets/Prototyping/Barrel-Connector-PJ-202A.pdf)
- MIDI DIN 5
- Mouse Bites (1mm apart, 0.5mm diameter)
- SPDT Toggle Switch
- SPDT Sub-Mini Toggle Switch
- [Bourns 20mm Slider](https://github.com/mcous/kicad-lib)
- [7x7mm DPDT Switch](https://de.aliexpress.com/item/1005002645412275.html?spm=a2g0o.productlist.main.1.c3be28cbannMsz&algo_pvid=b84a1a44-6e45-42bc-ab5f-0a42658991f2&aem_p4p_detail=202302270921007686169104873560013799282&algo_exp_id=b84a1a44-6e45-42bc-ab5f-0a42658991f2-0&pdp_ext_f=%7B%22sku_id%22%3A%2212000021537435076%22%7D&pdp_npi=3%40dis%21EUR%211.35%210.92%21%21%21%21%21%402100b0d116775184605491602d06c7%2112000021537435076%21sea%21DE%210&curPageLogUid=O6VH6Mog8CK8&ad_pvid=202302270921007686169104873560013799282_1&ad_pvid=202302270921007686169104873560013799282_1)

#### WGD through-hole set

White shapes that show the part and its value, so a board can be built without a list. Legs are 7.62 mm apart for resistors and diodes, 5.08 mm for ceramic and film capacitors.

- `R_*_WGD`: resistors 100 to 10M, 7.62 mm
- `C_*_WGD`: ceramic 100p, 470p, 10n, 100n, film 2.2n and 220n, electrolytic 10u
- `D_4148_WGD`, `D_5819_WGD`: the same with `_Mirror` for the other direction, square pad = cathode
- `TO92_BC557_WGD`, `TO92_79L05_WGD`
- `DIP14_TL074_WGD`, `DIP14_CD4013_WGD`, `DIP8_TLC555_WGD`
- `Tuning_Pair_Left_WGD`, `_Right_WGD`, `_NTC_WGD`: two BC557 and a thermistor that touch, for exponential converters. Place all three at the same position
- `Trimmer_3296W_WGD`: 25 turns, screw on top
- `ToggleSwitch_SPDT_SUBMINI_WGD`, `ToggleSwitch_DPDT_SUBMINI_WGD`: sub-mini toggles, slots 2.2 × 1.0 mm that take solder lugs and PC pins. Lugs need a nut behind the panel, because the outer ones are shorter
- `Eurorack_Power_Header_WGD_Lying`, `Expansion_Header_2x04_WGD`: pin headers that hold themselves while soldering
