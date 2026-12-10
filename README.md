# anom_int_2024 — OSF data and preregistrations (mirror)

Mirror of the open data and preregistrations for:

> Guerrer, G., Walleczek, J., von Stillfried, N., Kffuri, S., & Moll, J. (2026).
> *Investigating the Claim of Anomalous Psychophysical Interactions Using a Rigorous
> Metascientific Framework.* PsyArXiv. https://doi.org/10.31234/osf.io/wkjdu_v1

Upstream (canonical): OSF project https://osf.io/vuscn. Mirrored 2026-12-11.
**The OSF project declares no licence.** All rights remain with the authors.
Mirror is kept for preservation and reproducibility only; it grants no licence. Cite the OSF original (osf.io/vuscn) and the paper (doi:10.31234/osf.io/wkjdu_v1).

| File | Upstream | SHA-256 |
|---|---|---|
| `data_anomalous_interactions.db` | osf.io/vuscn | see `SHA256SUMS` |
| `prereg_anomalous_interactions.pdf` | PR1, OSF Registries osf.io/ydcpz | |
| `prereg_anomalous_interactions_part2.pdf` | PR2, OSF Registries osf.io/xj9ws | |

## Database

SQLite. 780 sessions: 390 participant + 390 sham. Group 1 = PR1 (Exps 1–4 × 60),
group 2 = PR2 (Exp 3 × 150). The `sessions` table holds both RAVA cores
(`rng_bytes_a` / `rng_bytes_b`), the target core (`feedb_rng_target`), and per-frame
feedback magnitudes. Participants are anonymised (integer `part_id`; `part_name` empty).

Related code (forked): vfp2/anom_int_2024 (analysis/experiment code, preregistered at
`1d140ef`), vfp2/rava8_rng (hardware, CC-BY-SA 4.0), vfp2/rava8_rng_firmware,
vfp2/rava_driver_py, vfp2/rava_driver, vfp2/rava_diagnostics_py, vfp2/rava_sync.
