# Stepan Zhulin

**Independent Researcher — Observational & Theoretical Cosmology**  
PhD in Mathematics, Lomonosov Moscow State University

[ORCID: 0009-0008-5871-3034](https://orcid.org/0009-0008-5871-3034) · [research@stepanzhulin.org](mailto:research@stepanzhulin.org) · [GitHub: @zstep-84](https://github.com/zstep-84)

---

## Research Interests

* **CMB Polarization & Cosmic Birefringence:** Anisotropic polarization rotation reconstruction, curved-sky quadratic estimators, rotated-Stokes end-to-end response calibration, and Galactic polarized-dust foreground mitigation (*Planck* PR4/NPIPE, *LiteBIRD*, Simons Observatory).
* **Spectroscopic Large-Scale Structure Tomography:** Tomographic cross-correlations with spectroscopic galaxy and quasar surveys (*DESI*, *Euclid*, Rubin LSST), empirical CMB-lensing galaxy-bias anchoring, and linear relativistic galaxy number-count transfer functions.
* **Ultralight Axions & Parity-Violating Electrodynamics:** Coupled homogeneous Friedmann–Klein–Gordon dynamics of axion-like particles (ALPs), early-dark-energy-motivated anharmonic potentials, spectator-backreaction limits, and thin-visibility recombination regimes.
* **Statistical Inference in Cosmology:** Hybrid low-multipole pixel-space QML and pseudo-*C<sub>L</sub>* estimators, finite-simulation Sellentin–Heavens Student-*t* posteriors, shared-map cross-covariance audits, and frequentist-calibrated quasi-likelihood methods.

---

## Preprints & Publications

### Spectroscopic Tomography of Anisotropic Cosmic Birefringence and Ultralight Axions with Planck PR4 and DESI DR1
**S. Zhulin** (2027) · *34 pages, 5 figures, 6 tables*  
**S. Zhulin** (2027) · *34 pages, 5 figures, 6 tables*  
[Code (`cb-desi-pr4`)](https://github.com/zstep-84/cb-desi-pr4) · [Zenodo Archive (`10.5281/zenodo.25864958`)](https://doi.org/10.5281/zenodo.25864958)

* **Tomographic measurement & lensing anchor:** Spectroscopic redshift-tomographic measurement of the birefringence–galaxy cross-spectrum *C<sub>L</sub><sup>βg</sup>*(*z<sub>s</sub>*) over 2 ≤ *L* ≤ 191, pairing 353 GHz-cleaned *Planck* PR4 (`NPIPE`) cross-split (1 × 2) and `SEVEM` reconstructions with 4,208,587 *DESI* DR1 (`iron/LSScats/v1.5`) galaxies and quasars across six disjoint redshift shells (0.10 ≤ *z* < 2.10), with linear galaxy bias anchored empirically to *Planck* PR4 CMB lensing (*C<sub>L</sub><sup>gκ</sup>* detected at +7.9σ to +11.8σ per shell).
* **Null consistency & systematics suite:** Across 400 scan-modulated simulations with an unfloored 72-bin sample covariance (2 ≤ *L* ≤ 30), the tomographic cross-spectra are consistent with zero birefringence–galaxy correlation (χ<sup>2</sup><sub>Hart</sub>/dof = 82.01/72, PTE = 21.5%; 58.61/66, PTE = 70.6% for *L* ≥ 3), in agreement with half-difference noise (PTE = 24.4%), full-mission PR4 `SEVEM` (PTE = 21.5%), and disjoint-frequency 143 × 217 GHz (PTE = 89.0%) checks.
* **Tomographic sensitivity gain & ALP bounds:** Direct comparison against a matched single-slice projection of the identical 4,208,587 tracers for an *n* = 3 potential *V*(φ) = *m*<sub>φ</sub><sup>2</sup>*f<sub>a</sub>*<sup>2</sup>[1 − cos(φ/*f<sub>a</sub>*)]<sup>3</sup> on a coupled Friedmann–Klein–Gordon background demonstrates a 2.5×–5.3× sensitivity gain across the oscillatory 10<sup>−31</sup>–10<sup>−29</sup> eV mass window under the baseline Bayesian Student-*t* posterior (3.7×–6.7× under a conservative signal-covariance quasi-likelihood). At *m*<sub>φ</sub> = 10<sup>−32</sup> eV (&vert;*θ<sub>i</sub>*&vert;/π = 0.99), the baseline posterior yields 95% credible upper limits *g*<sub>φγ</sub>*f<sub>a</sub>* ≤ 2.70 × 10<sup>4</sup> (*g*<sub>φγ</sub> ≤ 2.70 × 10<sup>−13</sup> GeV<sup>−1</sup> at *f<sub>a</sub>* = 10<sup>17</sup> GeV; ≤ 2.03 × 10<sup>−13</sup> GeV<sup>−1</sup> in PR4 `SEVEM`), loosening by +16.2% to ≤ 3.14 × 10<sup>−13</sup> GeV<sup>−1</sup> when propagating signal-induced cosmic variance.

---

## Open-Source Software & Data Products

* **[`cb-desi-pr4`](https://github.com/zstep-84/cb-desi-pr4)** (`v1.0.0` · MIT License · [DOI: `10.5281/zenodo.25864958`](https://doi.org/10.5281/zenodo.25864958))  
  Reproducible Python package (`cb_desi`), CLI pipeline, SHA-256 raw-data manifest, and precomputed summary matrices for spectroscopic cosmic-birefringence × LSS tomography:
  * `(1 − α_ν)`<sup>`−1`</sup>-compensated 353 GHz polarized-dust cleaning and paired pixel-space rotated-Stokes injection calibration for curved-sky `cmblensplus` *EB* quadratic estimators.
  * *DESI* DR1 `v1.5` tomographic map builders and hybrid pixel-space two-field QML (2 ≤ *L* ≤ 12) + mode-decoupled `NaMaster` (13 ≤ *L* ≤ 191) cross-spectrum and CMB-lensing bias routines.
  * Coupled homogeneous Friedmann–Klein–Gordon background solver, `CAMB`-benchmarked linear relativistic galaxy number-count transfer kernels, and Sellentin–Heavens Student-*t* / determinant-free quasi-likelihood inference with 30,000-trial frequentist coverage tables.

---

## Contact

For academic inquiries, code questions, or collaboration: **[research@stepanzhulin.org](mailto:research@stepanzhulin.org)**
