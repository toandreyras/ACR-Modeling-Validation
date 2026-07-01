# ACR OSF Code Package

This package contains the locked analysis code for the ACR pre-registration.

## Files
- `metrics_core.py` — core implementation of all Appendix A metrics.
- `run_metrics_batch.py` — minimal command-line runner for a single subject.
- `requirements.txt` — Python dependencies.
- `OSF_CODE_MANIFEST.json` — package manifest with SHA-256 hashes.

## Metrics implemented
- empirical FC
- Fisher z FC
- W_SC spectral normalisation
- Hopfield attractor search
- FC similarity
- beta_optimal
- beta_nstar
- n_eff
- overlap distribution P~(q)
- excess kurtosis kappa
- D_m
- Resilience Index (PCC, DLPFC)
- simulated ccPAS and rTMS DeltaFC
- criticality ratio CR
- exploratory Psi(s)

## Example
python run_metrics_batch.py \
  --subject-id sub-01 \
  --roi-timeseries sub-01_schaefer100_timeseries.tsv \
  --wsc sub-01_schaefer100_wsc.csv \
  --motion sub-01_desc-confounds_motion.tsv \
  --tr 0.8 \
  --out-prefix sub-01

## Expected outputs
- `<prefix>_empirical_fc.csv`
- `<prefix>_empirical_fc_z.csv`
- `<prefix>_sim_curve.csv`
- `<prefix>_q_values.csv`
- `<prefix>_ptilde_q.csv`
- `<prefix>_metrics.json`
- `<prefix>_delta_fc.json`
