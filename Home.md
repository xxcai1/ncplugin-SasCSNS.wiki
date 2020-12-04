This is a general purpose small angle scattering plugin for NCrystal. Notice that NCrystal describes scatterings at the atomistic level, hence the scattering cross section used in this model is in the unit of barn per atom, but not the commonly assumed barn per nano-particle.   

The initial goal of this plugin is to take small angle scattering into account when simulating neutron transport in an isotropic sample. SasCSNS should support some simple module functions, as well as user provided I(Q) curves by the means of data points or closed-form expression. 

The scattering of interest is defined as

<img height="48" src="https://latex.codecogs.com/svg.latex?\sigma_{tot} = \int\int \frac{d\sigma}{d\Omega dE} \delta(\hbar \omega) d\Omega dE" title="EqElasticMaster" />

Numerically, SasCSNS calculates the total cross section 

<img height="48" src="https://latex.codecogs.com/svg.latex?\sigma_{tot} = \int \frac{d\sigma}{d\Omega} d\Omega = \int I(Q) d\Omega =\int\int I(Q) \sin(\theta) d\theta d\phi" title="EqElastic" />


Because

<img height="48" src="https://latex.codecogs.com/svg.latex?\sin(\theta)d\theta = \frac{Q}{k_ik_f}" title="Eqf1" />
   
For isotropic sample, the total cross section is reduced to

<img height="48" src="https://latex.codecogs.com/svg.latex?\sigma_{tot} =  \frac{ 2\pi}{k_i^2}  \int_0^{2k_i} I(Q) Q dQ" title="Eqf1" />

Rejection sampling method is employed to the I(Q) curve and model scattering. In such a method, only the shape of curve affects the distribution. (see https:// doi.org/10.1016/j.jcp.2018.11.043)

If indicent energy exceeds the upper bound of the I(Q) curve, the curve will be padded with zeros to extend the range. This approximation for elastic scattering is valid when the upper limit Q is a few Aa^-1, where the contribution from atomic structure becomes strong.   
   

